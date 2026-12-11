# Submission

Fork URL: <!-- paste the URL of your fork here -->

## Files to commit

- [ ] `terraform/` with your `.tf` files (no state, no `.terraform/`)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the error of the second `terraform apply` while the first held the lock. What was written in S3 to cause it (`.tflock`), and what do you do if the process holding the lock crashed (`terraform force-unlock`) and what could go wrong?

**Your answer:**

```text
terraform -chdir=terraform apply
╷
│ Error: Error acquiring the state lock
│ 
│ Error message: operation error S3: PutObject, https response
│ error StatusCode: 412, RequestID: 584VTXKYP30SG0PR, HostID:
│ ie60lK3LxlAAuPvOa/XN/rYQZqo32+YbY8YFbAC8gMax3gdmvU2OcRmBcOt5eCpsOqMuZ+wDcrPsmlo29CvXb5Ct5AZFqm1N,
│ api error PreconditionFailed: At least one of the
│ pre-conditions you specified did not hold
│ Lock Info:
│   ID:        1a4c3f47-582f-ca0e-070d-b4790036d954
│   Path:      clippy-tfstate-saravanan-686699774218/clippy/staging/terraform.tfstate
│   Operation: OperationTypeApply
│   Who:       sarav@Saravanan
│   Version:   1.17.3
│   Created:   2026-12-11 13:17:41.654398864 +0000 UTC
│   Info:      
│ 
│ 
│ Terraform acquires a state lock to protect the state from being
│ written
│ by multiple users at the same time. Please resolve the issue
│ above and try
│ again. For most commands, you can disable locking with the
│ "-lock=false"
│ flag, but this is not recommended.
```

Terraform wrote `terraform.tfstate.tflock` object to S3 to prevent concurrent applies. If the process holding the lock crashed, I would verify that no terraform operations are running (by me or by my team), temporarily stop my team on using any terraform operations on this project and then use `terraform force-unlock <ID>`. Otherwise, unlocking could cause concurrent state modifications and state corruption.

### Q2. Paste `aws s3api list-object-versions` for your state key. Which version would you restore after a bad apply and how did you do it? What did `terraform plan` say afterwards?

**Your answer:**

```json
{
    "Versions": [
        {
            "ETag": "\"a1e0877170a4ab77cbdfc1001c3ff24e\"",
            "ChecksumAlgorithm": [
                "SHA256"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 5742,
            "StorageClass": "STANDARD",
            "Key": "clippy/staging/terraform.tfstate",
            "VersionId": "kYqYozpWaHV3vRBLUGuGn4pJbtus.MKd",
            "IsLatest": true,
            "LastModified": "2026-12-11T13:36:11+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"09bf164ba5534d9d2180dea55a912166\"",
            "ChecksumAlgorithm": [
                "SHA256"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 5744,
            "StorageClass": "STANDARD",
            "Key": "clippy/staging/terraform.tfstate",
            "VersionId": "7x4xoaHl4Obg0drJx454oJltKqQVwsOf",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:13:53+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"cf07a76898c1b7abd2ba7a4f01f50a46\"",
            "ChecksumAlgorithm": [
                "SHA256"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 5750,
            "StorageClass": "STANDARD",
            "Key": "clippy/staging/terraform.tfstate",
            "VersionId": "V4rEEjT2gdsB9Ro6hf69oJnuWU6K0BMk",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:08:26+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"512ea443b7521c6ec1484e6be2378d45\"",
            "ChecksumAlgorithm": [
                "SHA256"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 254,
            "StorageClass": "STANDARD",
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "n2PIzhW_gXQSM81edbxherDy6qlRAoTi",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:35:59+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"31d9e1c476eecc02b29569a294d2d41c\"",
            "ChecksumAlgorithm": [
                "SHA256"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 254,
            "StorageClass": "STANDARD",
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "cAA0KNM2AsHxr3vmFQI9jpR4h7RYvjww",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:17:43+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"3edfdcb92361260db3ec1469ef1b006c\"",
            "ChecksumAlgorithm": [
                "SHA256"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 254,
            "StorageClass": "STANDARD",
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "2JhYaPOvyc48Z31NeWjNF8035NaVmEk0",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:17:29+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"244e813556040fcf5206dc1276a9873b\"",
            "ChecksumAlgorithm": [
                "SHA256"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 254,
            "StorageClass": "STANDARD",
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "HntEM8mj0MrMaIZO4AVYPhDms46eaEzp",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:16:40+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"6ec7a7537a09fbcff4bef380899906d5\"",
            "ChecksumAlgorithm": [
                "SHA256"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 254,
            "StorageClass": "STANDARD",
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "jOz1UZMybUflqENcomL10oQOo0uQTQ9E",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:13:47+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        },
        {
            "ETag": "\"e68c1d8a5f081bf8bc7dd2c872710dbb\"",
            "ChecksumAlgorithm": [
                "SHA256"
            ],
            "ChecksumType": "FULL_OBJECT",
            "Size": 263,
            "StorageClass": "STANDARD",
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "6M6rsbXA4p1QGOIcUnex9uhzLzQWab31",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:08:18+00:00",
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            }
        }
    ],
    "DeleteMarkers": [
        {
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            },
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "VuuDTVh68ZcnawiQt7R9KMJr10e1oLQw",
            "IsLatest": true,
            "LastModified": "2026-12-11T13:36:12+00:00"
        },
        {
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            },
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "JfuL0jeQQT8wOJfDEUar1EH5gwOU0gRj",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:22:07+00:00"
        },
        {
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            },
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "1xpOE8xSJZxl8tgi7yT3Bw_hJ4_ZdsKu",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:17:34+00:00"
        },
        {
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            },
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "Vj0_rAvLirB5.pngFyINSJqIRUXcVjQJ",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:16:46+00:00"
        },
        {
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            },
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "l8QHVscDdSuqYCeiIW2N5V7RerkYC4Xc",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:13:53+00:00"
        },
        {
            "Owner": {
                "ID": "2c8449331015d6389db9f90b3655ee636ecfcbb3e34b0675383dafa76272a6d4"
            },
            "Key": "clippy/staging/terraform.tfstate.tflock",
            "VersionId": "haIE99lpB6hTkq45wYT5dAqG5CyCCa5D",
            "IsLatest": false,
            "LastModified": "2026-12-11T13:08:26+00:00"
        }
    ],
    "RequestCharged": null,
    "Prefix": ""
}
```

For the `"Key": "clippy/staging/terraform.tfstate"`, there are only 2 version, one is the latest, i.e., `"IsLatest": true` and the other is `"IsLatest": false`. We know that the latest version is bad so we can apply the previous version with the commands `aws s3api get-object --bucket clippy-tfstate-saravanan-686699774218 --key clippy/staging/terraform.tfstate --version-id 7x4xoaHl4Obg0drJx454oJltKqQVwsOf old.tfstate` to save in local "old.tfstate" and then `ws s3api put-object --bucket clippy-tfstate-saravanan-686699774218 --key clippy/staging/terrafor
m.tfstate --body old.tfstate` which replaces the latest version of the object with this `old.tfstate` under a new versionId (so the version history is preserved). They right after we updated in the local "main.tf" with the correct values, and try `terraform plan`, we still would see the version change (`~ version         = 2 -> (known after apply)`), which is perfectly fine.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**

```text
Your handle (from your IAM user name): saravanan
== Your code ==
PASS  terraform fmt -check is clean
PASS  a backend "s3" block exists
PASS  the backend uses the bucket clippy-tfstate-saravanan-686699774218
PASS  the backend uses native locking (use_lockfile = true), not DynamoDB
PASS  the backend has encrypt = true and a key
PASS  no state file, .terraform/ or tfvars committed
PASS  no AWS keys in the repository
== The state bucket ==
PASS  the bucket clippy-tfstate-saravanan-686699774218 exists
PASS  versioning is Enabled
PASS  default encryption is on
PASS  all four public access block options are on
PASS  the state object clippy/staging/terraform.tfstate exists in the bucket
PASS  the state has at least 3 versions (initial migration, the bad apply, your rollback)
PASS  no stale lock is left (clippy/staging/terraform.tfstate.tflock)
== Terraform and the real world ==
PASS  no local state file: terraform/terraform.tfstate is absent or empty
PASS  the remote state tracks the three parameters
PASS  the three real parameters hold the values in the code (the bad apply is undone)
PASS  terraform plan finds nothing to change

ALL CHECKS PASSED (18/18)
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**

```text
Checking account 686699774218
Your handle: saravanan
PASS  no parameters under /clippy/saravanan/staging
PASS  the state bucket clippy-tfstate-saravanan-686699774218 is gone
PASS  no .terraform/ directory or state file left in terraform/

TEARDOWN VERIFIED (3/3) in account 686699774218
```
