# xevmafix: games survive waking from sleep

Step 15 of the fix pack. Without it, FF7 Rebirth (and probably any big game) freezes about 2 seconds after the OXP3 wakes from sleep and says it's out of memory. It isn't. It had 11-16 GB free every time.

## What's wrong

On Panther Lake xe moves every GPU buffer out of the GPU's view on suspend. On wake the first submit has to rebind every mapping at once and `xe_vma_ops_alloc()` asks `kmalloc` for one 384-byte entry per mapping in a single block. FF7R has about 33,500 mappings which means 12.9 MB. `kmalloc` tops out at 4 MB which means it can never succeed. Mesa keeps retrying and gives up with `intel: the execbuf ioctl keeps returning ENOMEM`.

Proof from kretprobes after resume on kernel 7.2.7:
- `xe_vma_ops_alloc` returned -ENOMEM 63 out of 63 times
- nothing else in the bind path failed (BO validate, TTM populate, page-table prepare)
- it happened 6 out of 6 times, even on a 25 second sleep and with stock SteamOS Mesa

## What the module does

It swaps that one allocation for `kvmalloc` (and the matching free for `kvfree`), which falls back to vmalloc when the block is too big. The array is only used by the CPU and doesn't need to be contiguous. Intel's drm-xe-next already does the same thing.

It does that with two kprobes, on `xe_vma_ops_alloc` and `xe_vma_ops_fini`. Before it touches anything it compares the code at both spots byte for byte against the kernel it was built for and refuses to load if they differ. It can't be unloaded which means turning it off takes a reboot.

After the fix: zero ENOMEM across every sleep since, including real wakes with FF7R open. On one boot it handled 2,337 oversized rebinds, the biggest 30,753 entries (11.8 MB).

## Reproducing without FF7R

`vmatest.c` makes N small Vulkan allocations, submits once, then keeps submitting for a while. Run it with ANV's slab allocator off, otherwise ANV packs small allocations into shared buffers and you get far fewer mappings:

```
cc -O2 -o vmatest vmatest.c -ldl
ANV_DEBUG=no-slab ./vmatest 20000 64 120 &
sleep 10 && sudo rtcwake -m no -s 25 && sudo systemctl suspend
```

On my OXP3:
- without the fix it prints `intel: the execbuf ioctl keeps returning ENOMEM` right after waking and the submits fail with -4 (device lost)
- with the fix the submits keep working and `--check` shows `largest 20024 entries (7 MB, over the 4 MB kmalloc limit: would have failed without the fix)`

Anything above about 10,900 mappings (4 MB / 384 bytes) hits it.

## Building

The `.ko` only loads on the exact kernel it was built for. CI ([`.github/workflows/modules.yml`](../.github/workflows/modules.yml), [`ci/build-modules.sh`](../ci/build-modules.sh)) checks the SteamOS main repository every 12 hours. For a new `linux-neptune-72` it builds the module in an Arch container with the SteamOS repositories (packages signature-checked, Valve keys in [`ci/holo-keyring`](../ci/holo-keyring)) and uploads `xevmafix-<kernel>.ko` with a `SHA256SUMS` list to the [`modules`](https://github.com/HHHHanasak1/onexplayer3-steamos-setup/releases/tag/modules) release. The script downloads the file for `uname -r` and installs it as `/var/lib/oxp3-fix/xevmafix-<kernel>.ko`; the unit loads `xevmafix-%v.ko`, so it skips on a kernel without a build.

Before building, [`ci/check-xe.py`](../ci/check-xe.py) checks the new `xe.ko`: the byte signatures in `xevmafix.c` at their offsets and the symbols `xehdrfix.c` probes. If they changed, the workflow fails and nothing is published for that kernel.

`build.sh` builds it on the device the same way for testing:

```
mkdir -p ~/xevmafix-build && cp xevmafix.c Makefile ~/xevmafix-build/ && ./build.sh
```

A module placed next to the script as `xevmafix-<kernel>.ko` is used instead of the download.

If a new kernel changes those two functions, the byte check refuses to load and the offsets in `xevmafix.c` need a look. When only the code in front of the two frees in `xe_vma_ops_fini` moves (7.3.9), a new row in `fini_layouts` is enough.

## Upstream

- Kernel patch sent to intel-xe: "drm/xe: Use kvmalloc for the VMA ops page-table update array" (Fixes `2e524668c440`, Cc stable)
- SteamOS: https://github.com/ValveSoftware/SteamOS/issues/2962

Once a SteamOS kernel ships the fix, this step can go.

The module is GPL-2.0 (`MODULE_LICENSE("GPL")`), since it's a Linux kernel module.
