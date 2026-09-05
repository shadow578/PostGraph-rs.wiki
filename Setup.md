first, install this service.
on windows, you can run the following command in an elevated powershell prompt to automatically download and install the service.
```powershell
irm https://raw.githubusercontent.com/shadow578/PostGraph-rs/refs/heads/main/scripts/Install-PostGraphService.ps1 | iex

```

on linux, you may use the sample systemd service in `scripts/postgraph.service`.
   
once installed, configure the service using the config cli: `postgraph config <...>`