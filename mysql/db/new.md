Let's break down your Dockerfile step by step, focusing especially on the `RUN` command in the builder stage, because that is where most of the dependency installation and compilation work happens.

# 1. Understanding the complete Dockerfile

Your Dockerfile has two stages:

1. Builder stage: Installs and prepares Python dependencies.
2. Runtime stage: Creates the final image and runs your payment application.

This is called a multi-stage Docker build.

How the multi-stage build works

Stage 1 — BuilderPython 3.9 Alpine

- Install build tools
- Install Python dependencies
- Store dependencies in `/install`

COPY --from=builder

Stage 2 — RuntimeFresh Python 3.9 Alpine

- Create non-root user
- Copy installed dependencies
- Copy application files
- Start uWSGI

# 2. Builder stage — line-by-line explanation

Your code:

dockerfile

```dockerfile
FROM python:3.9.25-alpine3.22 AS builder

WORKDIR /app

COPY requirements.txt .

# COPY payment.ini .
# COPY *.py .

RUN apk add --no-cache --virtual .build-deps gcc musl-dev linux-headers python3-dev \
    && pip3 install --prefix=/install -r requirements.txt \
    && apk del .build-deps
```

### Line 1: FROM

dockerfile

```dockerfile
FROM python:3.9.25-alpine3.22 AS builder
```

- `FROM`: Specifies the base image.
- `python:3.9.25`: Python version.
- `alpine3.22`: Alpine Linux version.
- `AS builder`: Gives this stage the name `builder`.

Why Alpine?

Alpine is a lightweight Linux distribution, which helps keep Docker images relatively small.

### Line 2: WORKDIR

dockerfile

```dockerfile
WORKDIR /app
```

Sets `/app` as the working directory inside the container.

If `/app` does not exist, Docker creates it.

All subsequent relative paths will use `/app`.

### Line 3: COPY

dockerfile

```dockerfile
COPY requirements.txt .
```

Copies your local `requirements.txt` file into `/app`.

For example:

Before:

text

```text
Your computer:
payment/
    Dockerfile
    requirements.txt
    payment.py
```

After:

text

```text
Container:
    /app/
        requirements.txt
```

The dot (`.`) means the current working directory, which is `/app`.

### Lines 4–5: Commented COPY commands

dockerfile

```dockerfile
# COPY payment.ini .
# COPY *.py .
```

These commands are commented out.

They do not execute during the build.

They would otherwise copy:

- `payment.ini` into `/app`.
- All Python files (`*.py`) into `/app`.

They are not needed in the builder stage because the builder is only installing dependencies.

# 3. Deep dive into the RUN command

This is the most important section.

dockerfile

```dockerfile
RUN apk add --no-cache --virtual .build-deps gcc musl-dev linux-headers python3-dev \
    && pip3 install --prefix=/install -r requirements.txt \
    && apk del .build-deps
```

Let's break it into three separate commands.

Command 1Install build dependencies

bash

```bash
apk add --no-cache --virtual .build-deps \
    gcc musl-dev linux-headers python3-dev
```

Command 2Install Python packages

bash

```bash
pip3 install --prefix=/install -r requirements.txt
```

Command 3Remove build dependencies

bash

```bash
apk del .build-deps
```

Let's understand each command.

## A. apk add

bash

```bash
apk add --no-cache --virtual .build-deps \
    gcc musl-dev linux-headers python3-dev
```

What is `apk`?

`apk` stands for Alpine Package Keeper.

It is the package manager used by Alpine Linux.

It is similar to:

| Linux distribution | Package manager |
| --- | --- |
| Alpine | apk |
| Ubuntu | apt |
| CentOS / RHEL | yum / dnf |
| Amazon Linux | dnf / yum |

Now let's break down the arguments.

1. `apk add`

Installs packages into the Alpine container.

2. `--no-cache`

Does not retain the local package index cache.

This helps reduce unnecessary image layers and storage.

3. `--virtual .build-deps`

This is particularly important.

It creates a virtual package group called `.build-deps`.

Instead of removing every installed package individually, you can remove the entire group later.

For example:

bash

```bash
apk del .build-deps
```

This removes the packages installed under that virtual group.

4. Understanding the packages

| Package | Purpose |
| --- | --- |
| `gcc` | C compiler |
| `musl-dev` | C library development files |
| `linux-headers` | Linux kernel header files |
| `python3-dev` | Python development headers |

Why do we need these packages?

Some Python packages contain C or C++ extensions.

For example, when you install certain Python libraries using pip, they may need to compile native code.

Without the required compiler and development headers, installation can fail.

Imagine your `requirements.txt` contains:

text

```text
uwsgi
requests
cryptography
```

Some packages or versions may need native compilation or additional development libraries.

The build tools provide what is needed to compile them.

## B. pip3 install

bash

```bash
pip3 install --prefix=/install -r requirements.txt
```

Let's break this down.

- `pip3`: Python package installer.
- `install`: Installs Python packages.
- `--prefix=/install`: Installs packages under `/install` instead of the default Python installation directory.
- `-r requirements.txt`: Reads package names and versions from `requirements.txt`.

Example requirements.txt:

text

```text
flask
uwsgi
requests
```

Normally, pip installs packages into the default Python environment.

But here you specify:

bash

```bash
--prefix=/install
```

So the dependencies are installed under `/install`.

The directory structure may look something like this:

text

```text
/install/
    lib/
        python3.9/
            site-packages/
                flask/
                uwsgi/
                requests/
```

Why do we install into `/install`?

Because we want to transfer these dependencies into the second Docker stage.

## C. apk del

bash

```bash
apk del .build-deps
```

This removes the temporary compilation tools installed earlier.

For example:

- gcc
- musl-dev
- linux-headers
- python3-dev

Why remove them?

Because these tools are required to build dependencies, but generally are not required to run the application.

Removing them reduces unnecessary files in the builder stage.

Important: This removal only affects the builder stage. The final runtime image is a separate image and never receives these build tools in the first place.

# 4. Runtime stage — line-by-line explanation

Now let's understand the second stage.

dockerfile

```dockerfile
FROM python:3.9.25-alpine3.22
```

This starts a fresh container image.

Notice that we don't use:

dockerfile

```dockerfile
FROM builder
```

Instead, we use the original Python Alpine image again.

This is what makes multi-stage builds useful.

The final image does not inherit all the builder's files and tools.

### Set working directory

dockerfile

```dockerfile
WORKDIR /app
```

Creates or selects `/app` as the working directory.

### Expose port

dockerfile

```dockerfile
EXPOSE 8080
```

Documents that the application uses port 8080.

Note: `EXPOSE` does not actually publish the port. You publish it when running the container with `-p`.

### Create a user

dockerfile

```dockerfile
RUN addgroup -S roboshop && adduser -S -G roboshop roboshop && \
    chown -R roboshop:roboshop /app
```

Breakdown:

1. Create group

bash

```bash
addgroup -S roboshop
```

Creates a system group named `roboshop`.

2. Create user

bash

```bash
adduser -S -G roboshop roboshop
```

Creates a system user named `roboshop` and adds it to the `roboshop` group.

3. Change ownership

bash

```bash
chown -R roboshop:roboshop /app
```

Changes ownership of `/app` to:

text

```text
User: roboshop
Group: roboshop
```

Why?

For security. Running applications as root is generally discouraged.

### Copy dependencies from builder

dockerfile

```dockerfile
COPY --from=builder /install /usr/local
```

This is one of the most important lines.

- `COPY`: Copies files.
- `--from=builder`: Copies from the stage named `builder`.
- `/install`: Source directory.
- `/usr/local`: Destination directory in the runtime image.

For example:

Builder:

text

```text
/install/
    lib/
        python3.9/
            site-packages/
                flask/
                uwsgi/
```

Runtime:

text

```text
/usr/local/
    lib/
        python3.9/
            site-packages/
                flask/
                uwsgi/
```

Now the runtime image has the installed Python dependencies.

### Copy application files

dockerfile

```dockerfile
COPY --chown=roboshop:roboshop payment.ini *.py requirements.txt .
```

Copies:

- `payment.ini`
- All Python files.
- `requirements.txt`

The `--chown` option ensures that the copied files belong to the `roboshop` user and group.

### Switch user

dockerfile

```dockerfile
USER roboshop
```

From this point onward, commands execute as the `roboshop` user rather than root.

### Start application

dockerfile

```dockerfile
CMD ["uwsgi", "--ini", "payment.ini"]
```

Starts the application using uWSGI.

- `uwsgi`: Starts the uWSGI server.
- `--ini`: Tells uWSGI to read its configuration file.
- `payment.ini`: Configuration file.

# 5. Understanding the Docker build process visually

Multi-stage builds — Containers@TACC 0.1 documentation

[containers-at-tacc.readthedocs.io](<https://containers-at-tacc.readthedocs.io/en/latest/advanced/01.multistage.html?utm_source=chatgpt.com>)

Here is the complete sequence:

1. Docker downloads the Python Alpine image
   dockerfile
   ```dockerfile
   FROM python:3.9.25-alpine3.22 AS builder
   ```
2. Creates `/app` and copies requirements.txt
3. Installs GCC and development dependencies
   Required to compile Python packages.
4. Pip installs Python dependencies
   Installs packages into `/install`.
5. Starts the second stage
   Creates a fresh Python Alpine image.
6. Creates the roboshop user
7. Copies dependencies from builder
   dockerfile
   ```dockerfile
   COPY --from=builder /install /usr/local
   ```
8. Copies application files
9. Starts uWSGI as roboshop

# 6. Docker commands to execute this Dockerfile

Build the image:

bash

```bash
docker build -t payment .
```

Breakdown:

- `docker`: Docker CLI.
- `build`: Build an image.
- `-t payment`: Assign the image the name `payment`.
- `.`: Use the current directory as the build context.

Run the container:

bash

```bash
docker run -d --name payment -p 8080:8080 payment
```

Breakdown:

| Argument | Meaning |
| --- | --- |
| `docker run` | Creates and starts a container |
| `-d` | Runs in detached mode (background) |
| `--name payment` | Names the container payment |
| `-p 8080:8080` | Maps host port 8080 to container port 8080 |
| `payment` | Image name |

Check container logs:

bash

```bash
docker logs -f payment
```

# 7. Test your understanding

Try answering these questions. They are particularly useful for Docker and DevOps interviews.

Docker knowledge check

0/5 answered

1. Why do we use AS builder in the first FROM instruction?

To assign a name to the build stage

To expose port 8080

To create a Linux user

2. What does --virtual .build-deps do?

Creates a Python virtual environment

Groups temporary Alpine packages so they can be removed together

Creates a Docker volume

3. Why do we use --prefix=/install with pip?

To install packages into a custom directory for copying into the runtime stage

To install packages globally on your host

To remove Python dependencies

4. What does COPY --from=builder do?

Copies files from your host machine

Copies files from the builder stage into the runtime stage

Copies files from the runtime stage to the builder

5. Why do we use USER roboshop?

To run the application as a non-root user

To install GCC

To expose port 8080

 Check answers

My recommendation: Pay special attention to `apk add`, `pip3 install --prefix=/install`, `apk del`, and `COPY --from=builder`. Understanding these four commands means you understand the core concept behind this multi-stage Dockerfile.