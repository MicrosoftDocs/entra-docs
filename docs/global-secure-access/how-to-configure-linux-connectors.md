---
title: Configure Linux connectors for Microsoft Entra Private Access (preview)
description: Deploy, register, verify, and upgrade the container-based Microsoft Entra private network connector on Linux for Microsoft Entra Private Access.
ms.topic: how-to
ms.date: 12/22/2026
ms.reviewer: katabish
ai-usage: ai-generated
# Customer intent: As an administrator, I want to deploy and maintain a Linux private network connector so that users can access private resources through Microsoft Entra Private Access.
---

# Configure Linux private network connectors for Microsoft Entra Private Access (preview)

The Microsoft Entra private network connector for Linux runs in a container on an Ubuntu host. It establishes outbound connections to Microsoft Entra Private Access so that users can reach resources in your private network. For an overview of connector deployment options, see [Microsoft Entra private network connectors](concept-connectors.md).

This article explains how to deploy a new Linux connector, verify its registration and connectivity, view logs, and upgrade an existing connector without registering it again. For Windows installation instructions, see [Configure Windows connectors](how-to-configure-connectors.md).

> [!NOTE]
> The Linux connector is in preview. This information relates to a prerelease product that might be substantially modified before release. Microsoft makes no warranties, expressed or implied, with respect to the information provided here. For more information, see the [Microsoft Entra preview terms](https://azure.microsoft.com/support/legal/preview-supplemental-terms/).

## Prerequisites

Before you begin, prepare the following resources:

- A Microsoft Entra tenant with the licenses required for Microsoft Entra Private Access. See [Global Secure Access licensing](overview-what-is-global-secure-access.md#licensing-overview).
- Your Microsoft Entra tenant ID.
- A Linux host that can reach the private resources you plan to publish and the required connector service endpoints. See [Allow access to URLs](how-to-configure-connectors.md#allow-access-to-urls). Don't apply inline TLS inspection or termination to the connector's service connections.
- A registration token or an application identity with the `Connector.Register` application permission and administrator consent. See [Prepare registration authentication](#prepare-registration-authentication).

### Prepare the Linux host

The deployment and upgrade scripts require:

| Requirement | Details |
| --- | --- |
| Operating system and architecture | Ubuntu 22.04 or later on `amd64`. Connector version 1.5.5195.0 doesn't support Ubuntu 26 or later; those versions require a connector version later than 1.5.5195.0. |
| Container runtime | A running local Docker Engine. Remote Docker daemons and Docker Desktop aren't supported. |
| Docker Compose | The Docker Compose v2 plugin, available to commands run with `sudo`. The legacy `docker-compose` command isn't supported. |
| Host logging | `systemd` version 245 or later, with `systemd-journald` active. |
| Downloads | `curl`, if the script downloads a package. A local image source doesn't require `curl` for image acquisition. |
| New deployments | ACL tools, including `setfacl` from the `acl` package, and permission to run the deployment script with `sudo`. |

Check the host prerequisites:

```bash
sudo docker version --format 'Docker Engine {{.Server.Version}}'
sudo docker compose version
systemctl --version | head -n 1
sudo systemctl is-active systemd-journald
curl --version | head -n 1
command -v setfacl
```

For Docker installation instructions, see [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) and [Install the Docker Compose plugin](https://docs.docker.com/compose/install/linux/). The connector scripts don't install Docker or change package repositories.

If Compose is missing, install the package that matches your existing Docker installation. Use `docker-compose-plugin` for Docker's official repository or `docker-compose-v2` for Ubuntu's `docker.io`. Don't mix package sources or replace an existing Docker installation.

For a new deployment, create a dedicated Linux account for non-root connector execution:

```bash
sudo useradd -r -s /usr/sbin/nologin entra-connector
```

Pass this account to the deployment script with `--account`. Without this option, the container runs as `root`.

## Download the connector package

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com/).
1. Browse to **Global Secure Access** > **Connect** > **Connectors**.
1. Select the Linux connector download and download `microsoft-entra-private-network-connector-linux.tar.gz`.
1. Transfer the package to the Linux host and extract it:

    ```bash
    tar -xzf microsoft-entra-private-network-connector-linux.tar.gz
    ```

The package provides the connector image, deployment and upgrade scripts, helper files, and deployment instructions. The main files are:

- `microsoft-entra-private-network-connector.tar`: The container image, including version-matched deployment tools.
- `deploy-linux-connector-all-in-one.sh`: The entry point for new deployments.
- `upgrade-linux-connector-all-in-one.sh`: The entry point for in-place upgrades.
- `helpers/`: Supporting script files.
- `Setup-ConnectorRegistrationApp.ps1`: The application registration helper, for the application identity authentication method.

Keep the extracted files and folders together. Don't run the underlying deployment steps individually.

The deployment script uses the image `.tar` in the same folder by default. If that image isn't present, it downloads the latest package from Microsoft. For other image sources, see [Image source options](#image-source-options).

## Prepare registration authentication

Choose one authentication method before you deploy. The token or application identity is used only during registration. After registration, the connector authenticates with its issued certificate.

> [!IMPORTANT]
> Don't pass raw tokens, client secrets, or certificate passwords in command-line arguments or environment variables. Use hidden prompts or protected credential files. Restrict access to credential files and transfer them securely to the host.

### Use a registration token

Obtain a registration token with audience `https://proxy.cloudwebappproxy.net/registerapp`. Follow the token acquisition instructions in [Register the connector using a token created offline](how-to-register-connector-powershell.md#register-the-connector-using-a-token-created-offline) on a Windows machine that supports interactive Microsoft Entra sign-in. Use the resulting token with the Linux deployment script, not the Windows connector registration command.

Provide the token through a hidden prompt with `--prompt-token`, or save only the token in a protected file and use `--token-file`.

### Use an application identity

Use the application registration helper to create or reuse a single-tenant application in your tenant:

1. On a PC that supports interactive Microsoft Entra sign-in, open PowerShell in the extracted package folder.
1. Run the helper:

    ```powershell
    .\Setup-ConnectorRegistrationApp.ps1
    ```

    The helper uses the `Microsoft.Graph.Authentication` module and offers to install it for the current user if it's missing. Sign in with an account that can create applications and grant administrator consent for the required permission.

    The helper grants `Connector.Register` with administrator consent and outputs the tenant ID, application client ID, and a Microsoft Entra admin center URL. To reuse an existing application, run the helper with `-ReuseExisting`.

1. Open the URL to add a client secret or certificate to the application.
1. Prepare the credential for the Linux host:
    - For a client secret, use the hidden prompt or a protected file that contains only the secret.
    - For a certificate, copy a PFX file, or a PEM certificate and separate PEM private key, to the host. For encrypted files, prepare a protected password file.

The application is used only for registration. After you register the connectors that need it, you can delete the application or remove its credentials.

## Deploy a connector

Run the deployment script from the extracted package folder on the Linux host. Replace the placeholders in the examples with your values.

The script loads the image, extracts version-matched tools, prepares the host, registers the connector, configures persistent journal logging, and starts the container.

### Deploy with a registration token

To enter the token at a hidden prompt, run:

```bash
sudo bash ./deploy-linux-connector-all-in-one.sh \
    --tenant-id <tenant-id> \
    --reg-auth-mode Token \
    --prompt-token \
    --account entra-connector \
    --container-hostname <connector-hostname>
```

For noninteractive token input, replace `--prompt-token` with `--token-file <protected-token-file>`.

### Deploy with an application client secret

To enter the application secret at a hidden prompt, run:

```bash
sudo bash ./deploy-linux-connector-all-in-one.sh \
    --tenant-id <tenant-id> \
    --reg-auth-mode ClientSecret \
    --reg-client-id <application-client-id> \
    --prompt-reg-client-secret \
    --account entra-connector \
    --container-hostname <connector-hostname>
```

For noninteractive secret input, replace `--prompt-reg-client-secret` with `--reg-client-secret-file <protected-client-secret-file>`.

### Deploy with an application certificate

For a PFX certificate, run:

```bash
sudo bash ./deploy-linux-connector-all-in-one.sh \
    --tenant-id <tenant-id> \
    --reg-auth-mode ClientCertificate \
    --reg-client-id <application-client-id> \
    --reg-client-certificate-path <pfx-file> \
    --reg-client-certificate-password-file <protected-password-file> \
    --account entra-connector \
    --container-hostname <connector-hostname>
```

For an unencrypted certificate, omit `--reg-client-certificate-password-file`. For a PEM certificate, set `--reg-client-certificate-path` to the certificate file and add `--reg-client-private-key-path <pem-private-key-file>`.

The script stages isolated credential copies for registration and removes them afterward. Original credential files remain your responsibility.

### Deployment options

The following options apply to new deployments. Run the script with `--help` for usage information.

| Parameter | Description |
| --- | --- |
| `--tenant-id <tenant-id>` | Required. The Microsoft Entra tenant ID. |
| `--reg-auth-mode <mode>` | Required. `Token`, `ClientSecret`, or `ClientCertificate`. |
| `--account <user>` | Linux account for non-root execution. |
| `--container-name <name>` | Container name, from 1 to 30 ASCII characters. Defaults to `entra-pa-connector`. |
| `--container-hostname <name>` | Hostname reported to the service and assigned to the container. Defaults to the container ID. |
| `--create-user-in-container <bool>` | Set to `true` to create the account inside the container. Defaults to `false`. |

### Image source options

For deployment or upgrade, choose at most one image source option:

| Option | Description |
| --- | --- |
| `--image-file <file>` | Use a local, uncompressed connector image `.tar` file. No image download is required. |
| `--tag <tag>` | Use an image already loaded in local Docker. No image download is required. |
| `--download-url <https-url>` | Download a connector package from a specified HTTPS URL. Requires `curl`. |

With no image source option, deployment first looks for the sibling image `.tar` and downloads the latest package if the image is absent. Upgrade downloads the latest package by default.

Local image sources remove the need to download the image during deployment or upgrade. They don't remove the connector's service connectivity requirements.

If you use detached signature verification, install `gpg` and `gpgv`, obtain Microsoft's Linux signing key as described in [Linux software repository for Microsoft products](/linux/packages), and pass both `--signing-key <file>` and `--signer-fingerprint <fingerprint>`. This option requires the corresponding signature files.

## Verify the deployment

After the script completes successfully:

1. Check that the container is running:

    ```bash
    sudo docker ps --filter "name=entra-pa-connector"
    ```

    Replace `entra-pa-connector` if you chose a different container name.

1. Check fresh [connector logs](#view-connector-logs) for startup or connectivity errors.
1. In the Microsoft Entra admin center, browse to **Global Secure Access** > **Connect** > **Connectors** and confirm that the connector appears as **Active**.
1. Assign the connector to the intended [connector group](concept-connector-groups.md) before assigning application traffic.
1. Test access to a private application through that group. An active status alone doesn't confirm end-to-end application connectivity.

Start with a test application. Use at least two connectors in a group for high availability. You can include a Windows connector in the same group while you evaluate the Linux connector.

If deployment fails, retain the script output and exit code. Check whether registration created connector state before repeating the deployment. Don't blindly repeat registration or delete connector data.

## Upgrade a connector

Use `upgrade-linux-connector-all-in-one.sh` from the latest Linux connector package. The upgrade preserves connector identity, registration, certificates, customer `appsettings.json`, container name, and Compose project. No registration token or application credential is required.

> [!IMPORTANT]
> Recreating the container briefly interrupts that connector's traffic. Upgrade redundant connectors one at a time, and verify each connector before upgrading the next.

Before you begin:

- Complete the [host prerequisites](#prepare-the-linux-host).
- Verify that the existing Compose-managed connector is installed under `/var/lib/microsoft/microsoft.entra.private.network.connector/<connector-id>/`, with `docker-compose.yml` and `config/TrustSettings.xml`.
- Download and extract the latest package, and keep its supporting files together.

To upgrade from the image included in the extracted package, run:

```bash
sudo bash ./upgrade-linux-connector-all-in-one.sh \
    --image-file ./microsoft-entra-private-network-connector.tar
```

Alternatively, run the upgrade script without an image source option to download the latest package from Microsoft:

```bash
sudo bash ./upgrade-linux-connector-all-in-one.sh
```

For an already loaded image or a custom download URL, use the [image source options](#image-source-options). Add `--connector-id <existing-connector-id>` to check a specific local connector ID; otherwise, the script discovers the single installed connector.

The script backs up the connector folder under `/var/lib/microsoft/microsoft.entra.private.network.connector/backups/<connector-id>/backup`, updates the configuration and image as needed, and verifies the recreated container. Any older backup is renamed rather than deleted.

After a successful upgrade, check fresh journal logs, confirm **Active** status in the Microsoft Entra admin center, and test a private application. Persistent host logging doesn't migrate existing Docker log history.

### Recover from an upgrade failure

Retain the script output, exit code, and reported backup path. The script doesn't automatically roll back, register the connector again, or delete connector data.

- If the script stops before step 6, fix the reported error and run it again.
- If it stops during step 6, fix the cause and run it against the **same target image** so that the saved `upgrade.state` can resume.

Don't register the connector again, delete its data, or manually restore an older configuration as a recovery shortcut.

## Manage the connector

Use Docker commands to manage the connector. Replace the default container name if you used a custom name.

| Action | Command |
| --- | --- |
| Check status | `sudo docker ps --filter "name=entra-pa-connector"` |
| Restart | `sudo docker restart entra-pa-connector` |
| Stop | `sudo docker stop entra-pa-connector` |
| Start | `sudo docker start entra-pa-connector` |

The connector's persistent host directory contains its registration, configuration, and Compose files:

```text
/var/lib/microsoft/microsoft.entra.private.network.connector/<connector-id>/
    config/
        TrustSettings.xml
        RegistrationConfig.json
        appsettings.json
    docker-compose.yml
    journal-namespace
```

### View connector logs

Deployment configures persistent logs in a dedicated `systemd-journald` namespace. Logs remain available across container recreation. Use `journalctl`, not `docker logs`, to read them.

Replace `<connector-id>` with the connector's directory name:

```bash
NAMESPACE="$(sudo cat /var/lib/microsoft/microsoft.entra.private.network.connector/<connector-id>/journal-namespace)"

sudo journalctl --namespace="$NAMESPACE" SYSLOG_IDENTIFIER="$NAMESPACE" \
    --since "1 hour ago" --utc --no-pager -o cat
```

To follow live logs:

```bash
sudo journalctl --namespace="$NAMESPACE" SYSLOG_IDENTIFIER="$NAMESPACE" \
    --utc -o cat -f
```

## Troubleshoot deployment and connectivity

Use the script output and journal logs to identify failures.

| Symptom | Action |
| --- | --- |
| Docker Compose isn't found under `sudo`. | Install the Compose v2 plugin for your Docker package source and verify it with `sudo docker compose version`. |
| Registration token expires. | Obtain a fresh token. Check for existing registration state before retrying. |
| Application identity registration fails. | Verify the application ID, `Connector.Register` application permission, administrator consent, and credential. |
| Configuration or certificate access is denied. | Check the account and host ACL setup reported by the deployment script. |
| The container reports `CONNECTOR_SERVER_NAME` or `TRUST_SETTINGS_PATH` isn't set. | Check the generated Compose configuration and retain the deployment error output before retrying. |
| No tunnel connections appear after startup. | Check DNS resolution, outbound service connectivity, and connectivity from the host to the private resource. |
| An older preview connector can't register. | Version 1.5.5093.0 can no longer complete new registration. Use the updated package. Existing registered connectors can be upgraded without registration. |

Additional support diagnostics are separate from normal deployment. Install support-assisted diagnostic tooling only when directed during an investigation.

## Related content

- [Microsoft Entra private network connectors](concept-connectors.md)
- [Microsoft Entra private network connector groups](concept-connector-groups.md)
- [Linux connector version release history](reference-linux-connector-release-history.md)
- [Configure Windows connectors](how-to-configure-connectors.md)
- [Configure Quick Access to your private resources](how-to-configure-quick-access.md)
- [Configure per-app access for Microsoft Entra Private Access](how-to-configure-per-app-access.md)
