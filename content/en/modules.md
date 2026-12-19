---
title: "Modules"
weight: 20
---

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
`fido.Open(ctx)` returns a ready `*authn.Key` for the first key; `Devices` with
`OpenDevice` chooses among keys. **It works for an elevated process only:** since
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

`svc` (v0.2.0) writes and manages Windows services: one `Run`, one `Install`,
safe defaults, every input validated, in place of the hand-wired
`golang.org/x/sys/windows/svc` code a program otherwise carries. It is a thin SCM
layer only (the dispatcher, install with a secure DACL, the event log); process
supervision stays with the consumer. Off Windows the management calls and the
event-log handler return `ErrUnsupported`, `IsService()` returns false, and `Run`
works in console mode.

Install:

```
go get github.com/go-mswin/svc@v0.2.0
```

Run: `svc.Run(name, handler)` runs under the Service Control Manager, and in
console mode (Ctrl+C) when the program is not a service. The handler receives a
context and a `ready` function; call `ready()` promptly once initialised, because
no wait hint is sent and Stop fails before it. After a requested stop the SCM is
always told exit code 0, so recovery never restarts a service the operator
stopped. An error or panic with no stop requested is reported as service-specific
exit code 1. `Install(Config)`, `Uninstall`, `Start`, `Stop` and `Status` manage
the service; the default account is the virtual account `NT SERVICE\<Name>`, and
`LocalSystem` only when named explicitly. `IsService()` tells whether the process
runs under the Service Control Manager. The error `Run` returns for a handler
panic carries its stack, so logging that error also logs source paths unless the
program is built with `-trimpath`.

Recovery: restart after 5 s, restart after 30 s, then nothing, with a 24 h reset
period. `Install` sets the SCM flag that applies the recovery actions to a handler
that returns an error or panics (a panic is recovered and reported as exit code
1), not only to a process death. **Microsoft documents that flag as taking effect
the next time the system is started**, so on a freshly installed service a
handler that returns an error or panics may not be restarted until Windows has
been rebooted; only a process death is covered by the recovery actions without it.
`Recovery{CrashOnly: true}` leaves the flag unset: a handler error or a recovered
panic then never restarts the service, only a process death does.

Event source and stop: `Install` adopts an event source that already exists under
the same name when its registry values are the ones it would write, and refuses any
other. **`Uninstall` removes the source by name, an adopted one included**, so do
not give two products one source name. `Stop` and `Uninstall` wait for a service
that is already stopping, and return `ErrTimeout` if it does not stop in time;
`Uninstall` never deletes a service that has not stopped.

SDDL rules: the default DACL is `D:P(A;;GA;;;BA)(A;;GA;;;SY)`. `ValidateSDDL`
refuses an Allow ACE that gives any SID other than Administrators and SYSTEM
`SERVICE_CHANGE_CONFIG`, `SERVICE_STOP`, `DELETE`, `WRITE_DAC` or `WRITE_OWNER`,
directly, by hex mask or through `GA`/`GW`/`GX`/`FA`/`FW`/`FX`, because such a
right is a path to LocalSystem or removes the service. It does not decide start
rights: `(A;;RP;;;AU)`, which lets any authenticated user start the service, is
accepted, and so are `SERVICE_START`, `SERVICE_PAUSE_CONTINUE` and
`SERVICE_USER_DEFINED_CONTROL` spelled directly (through `GX`/`FX` they are
refused, as those also carry stop). **Whether to grant them is the caller's
decision.** An SDDL that would lock out both Administrators and SYSTEM is also
refused: together they must keep at least `WRITE_DAC`, `DELETE`,
`SERVICE_CHANGE_CONFIG`, `SERVICE_STOP` and `SERVICE_QUERY_STATUS`, and a Deny
ACE placed before they have gained all of them is refused. `Exe` and `Args`
containing `%` are refused. Invalid input is refused, never corrected.

**Not verified on a real Windows: no service has been created, started or
deleted.** The Windows CI lane runs read-only tests (`Status` of a missing service,
`IsWindowsService`, SDDL samples, the service adapter) and one that writes and
deletes a scratch registry key under HKCU; it never touches the real EventLog key.
Unproven: `CreateService` with a virtual account and a NULL password, that a handler
that errors or panics is restarted, creating or adopting an event source on the real
EventLog key, the wait on a stopping service, `SetServiceObjectSecurity`,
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
