# Watchtower single-GPU provider demo

This is a self-hosted, single-provider demo. It does not provision machines or allow buyers to submit code. A buyer first creates a real order on ME testnet; the relay verifies that confirmed order and its request hash before queueing one fixed GPU matrix workload. The provider reviews the returned receipt and signs the existing `deliver` transaction from their own wallet. The buyer still accepts or refunds on-chain.

The worker never receives wallet keys and never signs chain transactions. Its receipt records claimed GPU metadata and an output hash; it is not proof of computation. Use only public, non-sensitive sample requests.

## Relay host setup

Use the friend's machine as the relay and GPU worker host. Node.js 22.12 or newer is required. Copy `provider/provider.env.example` to the project root as `.env.provider`. Fill in the existing ME market address, the documented ME RPC, the provider wallet's public address, and the exact website origin. The relay connects to the RPC server-side, so HTTP is acceptable there. Generate a random `PROVIDER_WORKER_TOKEN` locally; do not put it in the website's public environment or send it in chat.

Start the relay from the project root:

```sh
npm run provider:relay
```

It binds to loopback by default. To let a separate public website reach it, expose port 8787 through an HTTPS tunnel. Do not open a router port. Set `NEXT_PUBLIC_ME_PROVIDER_RELAY_URL` on the website to the tunnel's HTTPS URL, and add the website's exact origin to `PROVIDER_ALLOWED_ORIGINS`. Keep this one-machine relay running during the demo; its JSON job store is local to the host and intended for a single relay process.

## GPU worker setup

The baseline worker uses NVIDIA CUDA and PyTorch. First inspect the GPU and OS, then install the NVIDIA driver and a CUDA-enabled PyTorch build compatible with that machine. Do not install the CPU-only PyTorch build. The workload is fixed at 12 multiplications of 384×384 float32 matrices and does not execute buyer-provided code.

Load the local provider environment and check that CUDA is available:

```sh
set -a
. ./.env.provider
set +a
python3 provider/worker.py --check
```

Start the worker in a second terminal on the same machine:

```sh
set -a
. ./.env.provider
set +a
python3 provider/worker.py
```

### Windows 11 (PowerShell)

Run these commands from the repository root. Create the local provider file from the example, then fill in the verified ME market address, provider's public wallet address, RPC, and exact website origin. The zero addresses in the example are placeholders; do not use them for a live relay. Keep `.env.provider` local (it is ignored by Git).

```powershell
Copy-Item .\provider\provider.env.example .\.env.provider
notepad .\.env.provider
git check-ignore .env.provider
```

Generate a fresh worker token locally and write it into the provider file without displaying it. Do not paste the token into chat or the website's public environment:

```powershell
$tokenBytes = New-Object byte[] 32
$random = [System.Security.Cryptography.RandomNumberGenerator]::Create()
$random.GetBytes($tokenBytes)
$workerToken = [BitConverter]::ToString($tokenBytes).Replace('-', '').ToLowerInvariant()
$envPath = (Resolve-Path .\.env.provider).Path
$envText = [System.IO.File]::ReadAllText($envPath)
$envText = [regex]::Replace($envText, '(?m)^PROVIDER_WORKER_TOKEN=.*$', "PROVIDER_WORKER_TOKEN=$workerToken")
[System.IO.File]::WriteAllText($envPath, $envText, [System.Text.UTF8Encoding]::new($false))
$random.Dispose()
Remove-Variable tokenBytes, random, workerToken, envText
```

In a PowerShell window for the relay, start it from the repository root. The npm script loads `.env.provider` for Node:

```powershell
npm run provider:relay
```

In a second PowerShell window, load the provider values into that process without printing them, check CUDA, then start the worker:

```powershell
Get-Content .\.env.provider | ForEach-Object {
    if ($_ -match '^\s*([A-Za-z_][A-Za-z0-9_]*)=(.*)$') {
        [Environment]::SetEnvironmentVariable($Matches[1], $Matches[2], 'Process')
    }
}

python provider\worker.py --check
python provider\worker.py
```

Use an isolated Python environment where CUDA-enabled PyTorch is installed; do not install the CPU-only build. For example, replace `python` above with the environment's interpreter path, such as `.\.venv\Scripts\python.exe`. Live relay setup must wait until the ME contracts have been deployed and the market address, contract roles, and provider address are verified. The worker does not need a wallet key.

The worker polls the relay over loopback; only the relay needs an HTTPS tunnel. If the friend has an AMD GPU or Apple Silicon, this NVIDIA worker needs a different backend and should not be run as-is.

## Demo sequence

1. The provider connects their wallet on chain 400 and publishes a fixed-workload offer.
2. The buyer connects a separate wallet, writes a public sample request, and pays MEC into escrow.
3. The browser submits the confirmed order and request text to the relay. The relay verifies the transaction sender, order state, provider address, and request hash against ME before queueing it.
4. The worker runs the fixed workload. The browser polls the public job ID and shows queued, running, and completed status plus the output and receipt.
5. The provider loads the receipt and signs **Record delivery** in their wallet. The buyer checks the result and accepts; if delivery misses the deadline, the buyer can refund.

The order is already on-chain if relay submission fails; the app reports that and leaves the existing manual handoff available. Do not use confidential prompts, credentials, or arbitrary code in this demo.

## Limits

This is a demonstrator for one friend-hosted GPU. It has a local JSON store, no redundant queue, no SLA, no multi-provider routing, no proof that a GPU executed the task, and no dispute resolution. Move to a durable hosted queue and add provider authentication/monitoring before allowing general public workloads.
