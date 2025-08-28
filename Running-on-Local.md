## 🐳 Running on Local (Not RunPod)

You can also run this Docker image locally on your machine (e.g., Docker Desktop on Windows, macOS, or Linux).
Use the following command:

```powershell
docker run `
  -d `
  -p 3001:3000 -p 8081:8080 -p 8889:8888 `
  -e TIME_ZONE=Asia/Seoul `
  -e ACCESS_PASSWORD="" `
  -e INSTALL_SAGEATTENTION=True `
  -e COMFYUI_EXTRA_ARGS="" `
  -e PRESET_DOWNLOAD="" `
  --gpus all `
  --add-host=host.docker.internal:host-gateway `
  -v comfyui:/workspace `
  --name ComfyUI `
  --restart always `
  sombi/comfyui:slim-torch2.8.0-cu128-dev
```

### 📂 Persistent Storage

The `-v comfyui:/workspace` option mounts `/workspace` to a Docker volume named `comfyui`.
This means:

* Even if you **remove or recreate the container**, all models, outputs, and custom files under `/workspace` are **preserved**.

### 🔑 Port Issues (Windows Fix)

If you cannot access the service (ports not opening properly), try this fix:

1. Stop NAT service:

   ```cmd
   net stop winnat
   ```
2. Restart the container:

   * If using **Docker Desktop** → simply restart container from Docker Desktop.
   * Otherwise (CLI):

     ```cmd
     docker start ComfyUI
     ```
3. Restart NAT service:

   ```cmd
   net start winnat
   ```

### 📂 Accessing Docker Volumes (Windows)

If you want to browse the volume contents directly in **Windows Explorer**, enter this path in the address bar:

```
\\wsl.localhost\docker-desktop\mnt\docker-desktop-disk\data\docker\volumes
```

