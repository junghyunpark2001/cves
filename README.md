# cves

Proof-of-concept code for vulnerabilities I found and reported.
Every bug here is fixed and publicly disclosed by the vendor.

| CVE | Target | Bug | Impact |
|---|---|---|---|
| [CVE-2026-47563](CVE-2026-47563/) | NVIDIA GPU driver (Linux) | NULL dereference in `nvidia_vma_access()` | Kernel oops (DoS) |
| [CVE-2026-47559](CVE-2026-47559/) | NVIDIA GPU driver | Unvalidated `hClientShare` in device allocation | Cross-UID GPU memory read/write |
| [CVE-2026-47591](CVE-2026-47591/) | NVIDIA GPU driver (Linux) | Read-only flag not propagated in NVOS32 OS-descriptor import | Local privilege escalation |

Advisory: [NVIDIA Security Bulletin 5861](https://github.com/NVIDIA/product-security/tree/main/2026/5861)

For research and education only. Run these only on machines you own.
