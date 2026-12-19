---
title: "Modules"
weight: 20
---

# Modules {#modules}

The modules of **go-mswin** listed here. Each links to its source and to
its generated API reference.

| Module | Reference |
| --- | --- |
| [`d3d11`](https://github.com/go-mswin/d3d11) | [pkg.go.dev](https://pkg.go.dev/github.com/go-mswin/d3d11) |
| [`fido`](https://github.com/go-mswin/fido) | [pkg.go.dev](https://pkg.go.dev/github.com/go-mswin/fido) |
| [`screencapture`](https://github.com/go-mswin/screencapture) | [pkg.go.dev](https://pkg.go.dev/github.com/go-mswin/screencapture) |
| [`sessionwatch`](https://github.com/go-mswin/sessionwatch) | [pkg.go.dev](https://pkg.go.dev/github.com/go-mswin/sessionwatch) |
| [`svc`](https://github.com/go-mswin/svc) | [pkg.go.dev](https://pkg.go.dev/github.com/go-mswin/svc) |
| [`webauthn`](https://github.com/go-mswin/webauthn) | [pkg.go.dev](https://pkg.go.dev/github.com/go-mswin/webauthn) |
| [`win32`](https://github.com/go-mswin/win32) | [pkg.go.dev](https://pkg.go.dev/github.com/go-mswin/win32) |
| [`winrt`](https://github.com/go-mswin/winrt) | [pkg.go.dev](https://pkg.go.dev/github.com/go-mswin/winrt) |

`d3d11` (v0.2.0) is a pure-Go binding of the part of Direct3D 11 that a compute
kernel needs, with package `dxgi` alongside; COM is reached through syscall, with
no cgo. It has run only on WARP, the software rasterizer of a Windows CI runner,
and on no GPU.

`fido` (v0.1.1) is a raw HID transport for FIDO security keys, in pure Go with no
cgo: it moves the 64-byte CTAPHID reports to and from a key so that
[go-authn/fido](https://github.com/go-authn/fido) can speak CTAP over it.
`fido.Open(ctx)` returns a ready `*authn.Key`; `Devices`, `Transport` and
`OpenDevice` choose among keys. **It works for an elevated process only:** since
Windows 10 version 1903 a normal process cannot open a FIDO HID device, which
`Open` reports as `ErrNotElevated` (`Elevated()` tells a program up front).
Use `webauthn` by default and this package only when you must drive the key
yourself and can run elevated. Windows on amd64 and arm64 only; elsewhere the
functions return `ErrUnsupported`. Verified on a Windows CI runner: the struct
layouts and enumeration with no key attached. **Not verified: any run against a
real key**, that is opening it, the overlapped read and write, cancellation, and
enumeration without elevation.

`sessionwatch` (v0.1.0) tells a program when the Windows session locks or
unlocks, or the machine suspends or resumes, or the session ends:
`Watch(ctx) (<-chan Event, error)` with `Lock`, `Unlock`, `Sleep`, `Resume` and
`Shutdown`, from a hidden message-only window registered with
`WTSRegisterSessionNotification` and `RegisterSuspendResumeNotification`, with no
cgo. Everywhere else `Watch` returns `ErrUnsupported`. Verified on a Windows CI
runner: the real window and both real subscriptions, with the messages posted by
the test. **Not verified: the system itself sending them when a real session
locks or suspends.**

`svc` (v0.1.0) writes and manages Windows services: one `Run`, one `Install`,
safe defaults, every input validated, in place of the hand-wired
`golang.org/x/sys/windows/svc` code a program otherwise carries. It is a thin SCM
layer only (the dispatcher, install with a secure DACL, the event log); process
supervision stays with the consumer. Off Windows every operation returns
`ErrUnsupported`.

Install:

```
go get github.com/go-mswin/svc@v0.1.0
```

Run: `svc.Run(name, handler)` runs under the Service Control Manager, and in
console mode (Ctrl+C) when the program is not a service. The handler receives a
context and a `ready` function; call `ready()` promptly once initialised, because
no wait hint is sent and Stop fails before it. After a requested stop the SCM is
always told exit code 0, so recovery never restarts a service the operator
stopped. An error or panic with no stop requested is reported as service-specific
exit code 1. `Install(Config)`, `Uninstall`, `Start`, `Stop` and `Status` manage
the service; the default account is the virtual account `NT SERVICE\<Name>`, and
`LocalSystem` only when named explicitly.

Recovery: restart after 5 s, restart after 30 s, then nothing, with a 24 h reset
period. `Install` sets the SCM flag that applies the recovery actions to a handler
that returns an error, not only to a crash. **Microsoft documents that flag as
taking effect the next time the system is started**, so on a freshly installed
service a handler that returns an error may not be restarted until Windows has
been rebooted; a process crash is covered by the recovery actions without it.

SDDL rules: the default DACL is `D:P(A;;GA;;;BA)(A;;GA;;;SY)`. No option grants
service-manager rights to a non-administrator: an Allow ACE giving any other SID
`SERVICE_CHANGE_CONFIG`, `SERVICE_STOP`, `DELETE`, `WRITE_DAC` or `WRITE_OWNER`,
directly, by hex mask or through `GA`/`GW`/`GX`/`FA`/`FW`/`FX`, is refused, as is
an SDDL that would lock out both Administrators and SYSTEM. Together they must
keep at least `WRITE_DAC`, `DELETE`, `SERVICE_CHANGE_CONFIG`, `SERVICE_STOP` and
`SERVICE_QUERY_STATUS`, and a Deny ACE placed before they have gained all of them
is refused. `Exe` and `Args` containing `%` are refused. Invalid input is refused,
never corrected.

**Not verified on a real Windows: nothing in this module has yet run on one.** The
Windows CI lane runs only read-only tests (`Status` of a missing service,
`IsWindowsService`, SDDL samples, the service adapter) and never creates, starts
or deletes a service. Unproven: `CreateService` with a virtual account and a NULL
password, that a handler that errors or panics is restarted, `SetServiceObjectSecurity`,
`ChangeServiceConfig2` for required privileges, and the event-log handler against a
real event log. Treat v0.x as unproven until a Windows run is recorded in its README.

`webauthn` (v0.5.0) asks Windows to authenticate somebody with a security key
through `webauthn.dll`, with no cgo. Since v0.5.0 it carries the `hmac-secret` and
`credProtect` extensions (`RegisterRequest.HMACSecret`, `RegisterRequest.CredProtect`,
`Request.HMACSalts`), which [theca](https://go-theca.github.io/docs/) v0.8.0 uses
for FIDO2 on Windows. hmac-secret needs WebAuthn API version 6; on an older
Windows the call fails with `ErrUnsupported`. Verified on Windows (API version 9):
the struct layouts and the read-back helpers. **Not verified: a call against a
real key.**

Descriptions live on the repositories themselves rather than being copied here, so
there is one place to correct when one changes.
