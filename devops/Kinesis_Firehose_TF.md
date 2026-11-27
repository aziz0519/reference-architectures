# Provisioning AWS Kinesis and Firehouse for Streaming Data Pipeline using Terraform
> Create an AWS Kinesis Firehose delivery stream that receives streaming records, appends a newline delimiter after each one, and delivers batched data to an S3 bucket. The Firehose must securely access the S3 bucket by assuming an IAM role via STS, following the principle of least privilege.

## Architecture Components
* `aws_s3_bucket`:The final destination for all Firehose records
* `aws_iam_role`: Grants Firehose the identity it needs via STS Assume Role
* `aws_iam_policy`: Scoped `s3:PubObject` permission on the bucket's ARN profile
* `aws_iam_role_policy_attachment`: Binds the policy to the role
* `aws_kinesis_firehose_delivery_stream`: The core pipeline resource. Uses `extended_s3_configuration` for buffering and the `AppendDelimiterToRecord` processor for newline formatting

## High Level Diagram
![FirehoseS3](./images/Firehose_S3_TF.png)

## Terraform Sample of `main.tf` 
```hcl
# ---------------------------
# S3 Bucket
# ---------------------------
resource "aws_s3_bucket" "firehose_bucket" {
  bucket = var.KKE_S3_BUCKET_NAME
}

# ---------------------------
# IAM Role for Firehose (STS Assume Role)
# ---------------------------
resource "aws_iam_role" "firehose_role" {
  name = var.KKE_FIREHOSE_ROLE_NAME

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Principal = {
          Service = "firehose.amazonaws.com"
        }
        Action = "sts:AssumeRole"
      }
    ]
  })
}

# ---------------------------
# IAM Policy for S3 Access
# ---------------------------
resource "aws_iam_policy" "firehose_s3_policy" {
  name = "firehose-s3-policy"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "s3:PutObject",
          "s3:PutObjectAcl"
        ]
        Resource = "${aws_s3_bucket.firehose_bucket.arn}/*"
      }
    ]
  })
}

# ---------------------------
# Attach Policy to Role
# ---------------------------
resource "aws_iam_role_policy_attachment" "firehose_attach" {
  role       = aws_iam_role.firehose_role.name
  policy_arn = aws_iam_policy.firehose_s3_policy.arn
}

# ---------------------------
# Firehose Delivery Stream
# ---------------------------
resource "aws_kinesis_firehose_delivery_stream" "firehose_stream" {
  name        = var.KKE_FIREHOSE_STREAM_NAME
  destination = "extended_s3"

  extended_s3_configuration {
    role_arn           = aws_iam_role.firehose_role.arn
    bucket_arn         = aws_s3_bucket.firehose_bucket.arn
    buffering_size     = 5
    buffering_interval = 300

    processing_configuration {
      enabled = true

      processors {
        type = "AppendDelimiterToRecord"

        parameters {
          parameter_name  = "Delimiter"
          parameter_value = "\\n"
        }
      }
    }
  }

  # Wait for the IAM policy to be fully attached before creating the stream
  depends_on = [
    aws_iam_role_policy_attachment.firehose_attach
  ]
}

```