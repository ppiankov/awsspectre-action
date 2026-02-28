# AWSSpectre Action

GitHub Action for [AWSSpectre](https://github.com/ppiankov/awsspectre) — detect AWS resource waste across EC2, EBS, RDS, ELB, NAT Gateways, snapshots, Elastic IPs, and security groups.

## What it does

- Downloads AWSSpectre binary (auto-detects latest version)
- Scans your AWS account for idle, orphaned, and stale resources
- Uses standard AWS authentication from environment variables, OIDC, or IAM role credentials
- Optionally uploads SARIF results to GitHub Security tab
- Exposes action-level exit codes for CI/CD workflows

## What it does NOT do

- Does not provision AWS credentials for you
- Does not delete or modify AWS resources
- Does not replace Cost Explorer or detailed billing analysis

## Usage

Set up AWS credentials before running this action. Recommended: use [`aws-actions/configure-aws-credentials`](https://github.com/aws-actions/configure-aws-credentials) in the workflow before `ppiankov/awsspectre-action`.

### Basic scan

```yaml
- uses: ppiankov/awsspectre-action@v1
```

### With OIDC auth

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: actions/checkout@v4
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789012:role/github-awsspectre
      aws-region: us-east-1
  - uses: ppiankov/awsspectre-action@v1
```

### Specific regions

```yaml
- uses: ppiankov/awsspectre-action@v1
  with:
    all-regions: 'false'
    regions: us-east-1,eu-west-1
```

### Cost threshold

```yaml
- uses: ppiankov/awsspectre-action@v1
  with:
    min-monthly-cost: '25.0'
```

### SARIF upload to GitHub Security tab

```yaml
- uses: ppiankov/awsspectre-action@v1
  with:
    format: sarif
    upload-sarif: 'true'
```

### Pin to specific version

```yaml
- uses: ppiankov/awsspectre-action@v1
  with:
    version: '0.1.0'
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `regions` | No | — | Comma-separated region filter |
| `all-regions` | No | `true` | Scan all enabled regions |
| `idle-days` | No | `7` | Lookback window for utilization metrics |
| `stale-days` | No | `90` | Age threshold for snapshots |
| `min-monthly-cost` | No | `1.0` | Minimum monthly cost to report (dollars) |
| `format` | No | `text` | Output format: `text`, `json`, `sarif`, or `spectrehub` |
| `profile` | No | — | AWS profile name |
| `timeout` | No | `10m` | Scan timeout |
| `version` | No | `latest` | AWSSpectre version (e.g., `0.1.0`) |
| `args` | No | — | Additional arguments passed to `awsspectre scan` |
| `upload-sarif` | No | `false` | Upload SARIF to GitHub Security tab (requires `format: sarif`) |

## Outputs

| Output | Description |
|--------|-------------|
| `exit-code` | Action-level exit code from the scan wrapper (`0=no findings`, `1=findings`, `2=error`) |
| `report-path` | Path to generated report file in the runner temp directory |

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | No waste findings detected above the configured threshold |
| 1 | Findings detected; reported as a workflow warning and surfaced via output |
| 2 | Configuration, authentication, download, or scan error |

## License

MIT
