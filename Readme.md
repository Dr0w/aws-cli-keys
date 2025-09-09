# AWS MFA Session Manager

A bash script that automates the process of obtaining temporary AWS credentials using Multi-Factor Authentication (MFA). This tool simplifies the workflow of authenticating with MFA and creating a new AWS profile with temporary credentials.

## Features

- Automatic detection and selection of MFA devices
- Support for multiple MFA devices with interactive selection
- Creates temporary AWS profiles with session tokens
- User-friendly prompts with default values
- Automatic credential expiration display
- Error handling and validation

## Prerequisites

Before using this script, ensure you have the following installed:

- **AWS CLI** - Command line interface for Amazon Web Services
- **jq** - Command-line JSON processor

### Installation of Prerequisites

#### AWS CLI
```bash
# macOS (using Homebrew)
brew install awscli

# Ubuntu/Debian
sudo apt-get install awscli

# Or using pip
pip install awscli
```

#### jq
```bash
# macOS (using Homebrew)
brew install jq

# Ubuntu/Debian
sudo apt-get install jq
```

## Setup

1. Make sure your AWS CLI is configured with your base credentials:
   ```bash
   aws configure --profile your-profile-name
   ```

2. Ensure you have an MFA device set up in your AWS IAM account (virtual MFA devices are supported, U2F devices are filtered out).

3. Make the script executable:
   ```bash
   chmod +x aws-mfa-session.sh
   ```

## Usage

Run the script:
```bash
./aws-mfa-session.sh
```

The script will guide you through the following steps:

1. **AWS Profile Selection**: Enter your existing AWS profile name (defaults to "default")
2. **MFA Device Selection**: If multiple MFA devices are found, you'll be prompted to select one
3. **MFA Code Entry**: Enter your 6-digit MFA code from your authenticator app
4. **Profile Naming**: Choose a name for the temporary profile (defaults to "original-profile-name-mfa")

## Example Output

```
Enter your AWS profile name (Default: default): myprofile
Fetching MFA devices...
Using MFA device: arn:aws:iam::123456789012:mfa/myuser
Enter your MFA code: 123456
Fetching temporary credentials...
Enter a name for the new profile (Default: myprofile-mfa): 

Success! Temporary credentials have been set up.
---------------------------------------------
Profile name: myprofile-mfa
Expiration  : 2024-01-15 14:30:45 UTC

To use these credentials:
1. For specific commands: aws s3 ls --profile myprofile-mfa
2. For this session: export AWS_PROFILE=myprofile-mfa

Remember to renew your credentials before they expire.
```

## Using the Temporary Credentials

After running the script, you can use the temporary credentials in two ways:

### Method 1: Profile-specific commands
```bash
aws s3 ls --profile myprofile-mfa
aws ec2 describe-instances --profile myprofile-mfa
```

### Method 2: Set as default for the session
```bash
export AWS_PROFILE=myprofile-mfa
aws s3 ls
aws ec2 describe-instances
```

## Important Notes

- **Credential Expiration**: Temporary credentials typically expire after 12 hours (default AWS behavior)
- **MFA Device Compatibility**: This script works with virtual MFA devices but filters out U2F hardware keys
- **Security**: The script creates a new profile in your AWS credentials file; ensure your `~/.aws/credentials` file has appropriate permissions
- **Renewal**: You'll need to run the script again before credentials expire

## Error Handling

The script includes error handling for common issues:
- Missing AWS CLI or jq installation
- No compatible MFA devices found
- Invalid MFA codes
- AWS API errors

## Script Behavior

- Uses `set -euo pipefail` for strict error handling
- Automatically detects and lists available MFA devices
- Filters out U2F devices that aren't compatible with `get-session-token`
- Provides clear feedback and instructions throughout the process

## Troubleshooting

### "No compatible MFA devices found"
- Ensure you have a virtual MFA device set up in IAM (not a U2F hardware key)
- Verify your AWS profile has the necessary permissions to list MFA devices

### "AWS CLI is required" or "jq is required"
- Install the missing dependencies as outlined in the Prerequisites section

### Invalid MFA code errors
- Ensure your device's time is synchronized
- Double-check the 6-digit code from your authenticator app
- Wait for a new code if the current one is about to expire

## Security Considerations

- The temporary credentials are stored in your local AWS credentials file
- These credentials have the same permissions as your original user account
- Temporary credentials automatically expire, reducing long-term security risks
- Consider using this script in environments where you need temporary elevated access