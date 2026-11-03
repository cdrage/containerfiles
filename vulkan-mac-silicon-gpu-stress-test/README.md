 **IMPORTANT NOTE:**
 **Description:**
 
 Runs a stress test on the GPU using Vulkan. This is meant to be ran on a Mac Silicon machine with a GPU.
 
 **Technical Description:**
 You must use Podman Desktop with Podman 5.2.0 or above and run a
 podman machine with libkrun support.
 

 Source code:
 This image uses patched Mesa packages from https://copr.fedorainfracloud.org/coprs/slp/mesa-libkrun-vulkan/.
 
 The package setup follows https://podman-desktop.io/docs/podman/gpu.

 **Running:**

 ```sh
 podman run -d \
 -p 6080:6080 \
 --device /dev/dri
 vulkan-mac-silicon-gpu-stress-test
 ```

 Then visit http://localhost:6080 in your browser.
 Install the patched Mesa driver for GPU access through libkrun.
 Download the vulkan stress test
 Run the vulkan stress test
