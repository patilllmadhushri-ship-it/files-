# Pi Startup Screen Branding - Research Notes

## Task

Rebrand Pi's startup screen to show **"QuickCall Agent"** instead of the default Pi branding.  
The customization should work both locally and inside Docker.

---

## Research Process

### Step 1: Reading the Documentation

First, I explored the Pi Coding Agent documentation:

- https://pi.dev/docs

While reading the docs, I found a section called **Extensions**, which included a subsection on **Customization**.

Inside that section, there was information about **Custom UI Interaction**, which seemed relevant for changing the startup screen branding.

### Key Learnings

- Extensions can modify the UI
- Extensions hook into lifecycle events
- Extensions are written in TypeScript and can extend Pi's behavior

---

### Step 2: Looking for Examples

The documentation referenced example implementations, so I searched for real examples on GitHub.

Repository explored:

- https://github.com/badlogic/pi-mono

Inside the repository, I found the examples folder:

- `packages/coding-agent/examples/extensions/`

There was a file named:

- `custom-header.ts`

This example looked directly related to customizing the startup screen header.

---

### Step 3: Understanding the Code

After opening `custom-header.ts`, I analyzed how the extension works.

I noticed that the following section controlled the startup header:

```ts
ctx.ui.setHeader()
```

From this, I understood that the header title and subtitle could be fully customized.

Using the example as reference, I created my own extension file:

- `quickcall-branding.ts`

I modified the render function and added custom branding text for:

- Title → **QuickCall Agent**
- Subtitle → Custom startup description

---

# Docker Setup and Testing

After testing the customization locally, the next goal was making it work inside Docker.

## Problem Faced

The extension file existed on the Windows host system, but inside Docker, Pi searches for extensions in a different directory.

Because of this, the custom branding was not loading automatically inside the container.

---

## Solution

I copied the extension file into the Docker image using the Dockerfile.

### Dockerfile Snippet

```dockerfile
COPY quickcall-branding.ts /root/.pi/agent/extensions/
```

---

## Building the Docker Image

```bash
docker build -t quickcall-agent .
```

---

## Running the Container

After building the image, I ran the Docker container normally.

When the container started:

- Pi automatically detected the extension
- Loaded the custom branding file
- Replaced the default Pi startup screen
- Displayed the custom **"QuickCall Agent"** header successfully

---

# Final Outcome

Successfully customized Pi's startup branding both:

- Locally
- Inside Docker containers

The startup screen now shows:

- **QuickCall Agent**
- Custom subtitle/header text

instead of the default Pi branding.
