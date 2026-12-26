<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme-kit/assets/divider-dark.svg">
  <img src="readme-kit/assets/divider-light.svg" width="100%" alt="">
</picture>

# <img src="readme-kit/assets/icons/wrench.svg" width="32" align="top" alt="">&nbsp; Running it

Everything below runs from the repository root in Windows PowerShell with the AWS CLI v2 signed in to the
account. If scripts are blocked, run them as `powershell -ExecutionPolicy Bypass -File deploy.ps1`. Setting
it up from a fresh clone is in [SETUP.md](SETUP.md).

| Section | What it covers |
|---|---|
| [Deploying a change](#deploying-a-change) | what `./deploy.ps1` does, step by step |
| [Day to day](#day-to-day) | the limit, styles, usage, logs, the fal balance and key rotation |
| [Where things are](#where-things-are) | the stack, packages, secrets and logs |
| [Limits](#limits) | images a day, calls at once, timeouts and reply size |
| [Access log and API key](#access-log-and-api-key) | who called, and how to ask for a key |
| [What it costs](#what-it-costs) | fal per image, AWS per month |
| [Taking it down](#taking-it-down) | removing everything it made |

## Deploying a change

```powershell
./deploy.ps1                    # deploy with the default limit of 1,000 images a day
./deploy.ps1 -ImagesPerDay 600  # or with another limit; name it every time, a plain run returns to 1,000
```

```mermaid
%%{init: {"theme":"base","fontFamily":"Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif","themeVariables":{"fontSize":"15px","primaryColor":"#F2E9FE","primaryTextColor":"#1E1B2E","primaryBorderColor":"#9148D2","secondaryColor":"#FAEECD","secondaryTextColor":"#1E1B2E","secondaryBorderColor":"#CD9200","tertiaryColor":"#F3F1FA","tertiaryTextColor":"#1E1B2E","tertiaryBorderColor":"#A7A3BC","mainBkg":"#F2E9FE","nodeBorder":"#9148D2","nodeTextColor":"#1E1B2E","lineColor":"#AA69E9","textColor":"#857F9E","edgeLabelBackground":"#F9F5FF","clusterBkg":"#F9F5FF","clusterBorder":"#D6B6FB","titleColor":"#762CB1","noteBkgColor":"#FAEECD","noteTextColor":"#1E1B2E","noteBorderColor":"#CD9200","actorBkg":"#F2E9FE","actorBorder":"#9148D2","actorTextColor":"#1E1B2E","actorLineColor":"#AA69E9","signalColor":"#AA69E9","signalTextColor":"#857F9E","labelBoxBkgColor":"#F2E9FE","labelBoxBorderColor":"#9148D2","labelTextColor":"#1E1B2E","loopTextColor":"#857F9E","activationBkgColor":"#E7D5FE","activationBorderColor":"#9148D2","sequenceNumberColor":"#FFFFFF","transitionColor":"#AA69E9","transitionLabelColor":"#857F9E","stateLabelColor":"#1E1B2E","stateBkg":"#F2E9FE","compositeBackground":"#F9F5FF","compositeTitleBackground":"#F2E9FE","attributeBackgroundColorOdd":"#FFFFFF","attributeBackgroundColorEven":"#F9F5FF","relationColor":"#AA69E9","relationLabelBackground":"#F9F5FF","relationLabelColor":"#1E1B2E"}}}%%
flowchart TB
  run(["./deploy.ps1"]) --> check{"styles.json<br/>present?"}
  check -->|no| stop["Stops and says<br/>how to fix it"]
  check -->|yes| zip["Zip of gateway/<br/>named by its hash"]
  zip --> bucket[("S3<br/>artifacts bucket")]
  bucket --> stack["CloudFormation<br/>create or update"]
  template["template.yaml"] --> stack
  stack --> stage["New deployment<br/>to stage v1"]
  stage --> url(["API URL printed"])
  classDef accent fill:#762CB1,stroke:#5F1C93,color:#FFFFFF
  class stack accent
```

1. `deploy.ps1` stops unless `gateway/styles.json` exists.
2. It creates the bucket `indian-painting-gateway-artifacts-<account id>` if it is missing.
3. It zips the `.py` and `.json` files of `gateway/` and uploads the zip as `lambda/<source hash>.zip`.
   The package is named after a hash of its source, so a deploy with unchanged code leaves the Lambda alone.
4. It deploys `template.yaml` as the stack `indian-painting-gateway`: the API, the Lambda and its role, the
   usage table, the two log groups and the role that lets API Gateway write its log.
5. CloudFormation does not publish later changes of routes and error replies to the stage by itself, so the
   script then publishes a fresh deployment to stage `v1`, even when the update of the stack failed.
6. If all went well, it prints the API URL.

A new deployment can take a minute to reach every API Gateway node; until then some requests may still see
the old behaviour.

## Day to day

| Task | How |
|---|---|
| Change the daily limit | `./deploy.ps1 -ImagesPerDay <n>`, on every later deploy too: without it the limit goes back to 1,000 |
| Change or add a style | Put its LoRA address and phrase in `gateway/styles.json`, then `./deploy.ps1` |
| See images started per day | `aws dynamodb scan --region ap-south-1 --table-name (aws cloudformation describe-stack-resource --region ap-south-1 --stack-name indian-painting-gateway --logical-resource-id UsageTable --query StackResourceDetail.PhysicalResourceId --output text) --query "Items[].[pk.S,images.N]" --output text` (the last 7 days) |
| Read the logs | `aws logs tail /aws/lambda/indian-painting-gateway --since 1h --region ap-south-1`; for the access log, `/aws/apigateway/indian-painting-gateway` |
| Check the fal balance | The billing page of the fal.ai dashboard |
| Rotate the fal key | Create a new key and store it with `aws secretsmanager put-secret-value --region ap-south-1 --secret-id indian-painting-gateway/fal-key --secret-string "<new key>"`. Running Lambda containers keep the old key, so make them start afresh with `aws lambda update-function-configuration --region ap-south-1 --function-name indian-painting-gateway --description "Starts FLUX LoRA jobs on fal.ai and returns their images. Key rotated <date>."`, then `fal keys revoke <old id>` |

When `styles.json` or the fal key changes, also update the local `.env` and the GitHub secrets
(`Get-Content -Raw gateway/styles.json | gh secret set STYLES_JSON`, `gh secret set FAL_KEY`).

## Where things are

| What | Where |
|---|---|
| API, Lambda, usage table, log groups | CloudFormation stack `indian-painting-gateway`, ap-south-1 |
| Lambda packages | S3 `indian-painting-gateway-artifacts-<account id>` |
| fal key (API-only) | Secrets Manager `indian-painting-gateway/fal-key`, made by hand, not by the stack |
| LoRA files | fal CDN; their addresses are in `gateway/styles.json`, which is not in git |
| Logs | CloudWatch `/aws/lambda/indian-painting-gateway` and `/aws/apigateway/indian-painting-gateway`, kept 30 days |
| Local copies of the secrets | `.env` in the repository root, not in git: fal key, styles, gateway URL |
| Copies for GitHub Actions | Repository secrets `FAL_KEY` and `STYLES_JSON`. No workflow uses them yet: every deploy is `./deploy.ps1` by hand. GitHub secrets cannot be read back, so they are not a way to recover the values. |

## Limits

| Limit | Value | Set by |
|---|---|---|
| Images a day | 1,000 by default; the count resets at midnight IST | `-ImagesPerDay`, the stack parameter `ImagesPerDay` |
| Lambda calls at once in the account | 1,000, raised by AWS on 21 November 2026 | the Lambda concurrency quota for ap-south-1 |
| Requests a second | 20 steady with bursts of 40, polls included; over it API Gateway answers `429` with a `{"message": ...}` body, not `{"error": ...}` | stack parameters `RequestsPerSecond`, `RequestBurst` |
| Lambda copies at once | 100, above what the stage's rate and burst let through at once, so API Gateway throttles first and a flood cannot use the account's 1,000 | stack parameter `FunctionConcurrency` |
| One call | 28 s for the Lambda, because API Gateway gives up after 29 s; 10 s for each call to fal, 15 s for the image download | `template.yaml`, `gateway/fal_queue.py` |
| One reply | Lambda's 6 MB, which is why images above one megapixel come back as JPEG | `gateway/generation.py` |

An image is counted when its painting starts, with a conditional update, so two pages at the same moment
cannot pass the limit together; if fal refuses the job, the image is given back. Polls are never counted.
Each day's counter expires a week after its last count, and DynamoDB then deletes it.

To check the concurrency quota of the account:

```powershell
aws service-quotas get-service-quota --service-code lambda --quota-code L-B99A9384 --region ap-south-1
```

## Access log and API key

API Gateway writes one JSON line per request (time, caller address, method, path, status, latency) to the
log group `/aws/apigateway/indian-painting-gateway`, kept 30 days, so a drained daily limit can be traced to
an address. The stack sets the account's API Gateway CloudWatch Logs role for it
([details](SETUP.md#api-gateway-logs-role)); `./deploy.ps1 -AccessLogs false` turns the log off. The choice stays
until you change it: a plain `./deploy.ps1` keeps the last value.

Both routes are open by default. `./deploy.ps1 -RequireApiKey true` makes both need an `x-api-key` header from the
stack's usage plan. Read the key with
`aws apigateway get-api-key --api-key <ApiKeyId from the stack outputs> --include-value --region ap-south-1`
and give it to the students; the API Gateway reply to a call without it is `403`. Calls from a page then
carry the key in its source, so it keeps out those who only know the address, not those who read the page. The
setting stays until you change it, so a plain `./deploy.ps1` keeps the key on; `./deploy.ps1 -RequireApiKey false`
turns it off and deletes the key, and turning it on again makes a new one.

## What it costs

- **fal.ai**: $0.035 per megapixel, each image rounded up to a whole megapixel
  ([price](https://fal.ai/models/fal-ai/flux-lora), read on 26 December 2026), so $0.035 for an image at
  768 × 768 and $0.105 at 1536 × 1536. At the default limit the most a day can cost is 1,000 images: $35 at the
  default size, $105 if every image were the largest size.
- **AWS**: Lambda, API Gateway, DynamoDB and S3 come to cents a month at this scale. The Secrets Manager
  secret is $0.40 a month.

## Taking it down

```powershell
$account = aws sts get-caller-identity --query Account --output text
aws cloudformation delete-stack --stack-name indian-painting-gateway --region ap-south-1
aws s3 rb "s3://indian-painting-gateway-artifacts-$account" --force --region ap-south-1
aws secretsmanager delete-secret --secret-id indian-painting-gateway/fal-key --region ap-south-1
fal keys list   # then: fal keys revoke <id>
```

The role for API Gateway's logs stays, because the account's setting names it
([details](SETUP.md#api-gateway-logs-role)). Secrets Manager keeps a deleted secret for 30 days before it is gone.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme-kit/assets/footer-dark.svg">
  <img src="readme-kit/assets/footer-light.svg" width="100%" alt="Kangra and Mughal, one prompt away. AI CoE, IIT Kharagpur, Indian miniature painting.">
</picture>
