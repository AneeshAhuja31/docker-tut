# Definitions:

## Virtual Machine
It is a fully isolated computing environment that runs a complete guest OS on top of a hypervisor.
- Each VM behaves like a separate computer, with its own kernel.

## Hypervisor
It is a software that creates and manages virtual machines by virtualizing the underlying hardware

## Container
It is a lightweight, isolated enviroment that runs an application and its dependencies using the host OS kernel

![image](./assets/image.png)
![image](./assets/image1.png)

## Docker Image
It is a read-only template that contains the application code, runtime, library, and dependencies needed to run a program. It is only a blueprint.

Image(Class) -> Container(Object)

- Image = blueprint (static)
- Container = running instance (dynamic)

| Aspect              | Docker Image                              | Docker Container                         |
|---------------------|-------------------------------------------|-------------------------------------------|
| Definition          | Read-only template with app + dependencies | Running instance of an image              |
| Nature              | Static (blueprint)                        | Dynamic (process in execution)            |
| Mutability          | Immutable                                 | Mutable (has writable layer)              |
| State               | At rest (not running)                     | In use (running or stopped)               |
| Storage             | Stored on disk (can be shared/pushed)     | Exists in memory/runtime (until stopped)  |
| Example             | `nginx:latest`                           | A running Nginx web server from that image|
