# Penetration Testing

This section documents hands-on penetration-testing labs completed in isolated, intentionally vulnerable environments. Each writeup records the methodology, commands, findings, exploitation steps, and lessons learned.

## VulnHub labs

| Machine | Focus | Walkthrough |
|---|---|---|
| DC-1 | Network reconnaissance, Drupalgeddon2, SSH enumeration, and SUID privilege escalation | [View DC-1](DC-1/README.md) |
| DC-2 | Web enumeration and Linux privilege escalation | [View DC-2](DC-2/README.md) |
| DC-3 | Joomla enumeration, authenticated exploitation, and Linux kernel privilege escalation | [View DC-3](DC-3/README.md) |
| Mr. Robot | Web application enumeration and Linux privilege escalation | [View Mr. Robot](MR-Robot/README.md) |

## Lab environment

These exercises are performed against vulnerable virtual machines in an isolated lab network. The techniques documented here are for educational purposes and should only be used on systems you own or have explicit permission to test.

## Learning goals

- Discover hosts and enumerate network services.
- Identify web technologies and potential vulnerabilities.
- Understand and validate exploitation paths.
- Enumerate Linux users, permissions, and SUID binaries.
- Practice privilege escalation and verify access.
- Document findings clearly, including limitations and lessons learned.

## About the writeups

The walkthroughs reflect my actual lab progress. Where assistance was used, it is disclosed in the relevant machine's completion notes. Unverified flags or steps are not claimed as completed.
