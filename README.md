# Echo Show Dash Builder Dashboard

This repository contains the Lovelace dashboard frontend for Echo Show Dash Builder.

![Echo Show Dash Builder](icon.png)

## Installation

1. In Home Assistant, open **Settings → Marketplace → Custom repositories → Add from link**.
2. Enter this repository URL:
   `https://github.com/icpiot/EchoShowDashBuilderDashboard`
3. Select **Dashboard**, add the repository, then install it from Marketplace.
4. Reload Home Assistant when prompted.
5. Install the separate **EchoShowDashBuilder** integration before opening **Settings → Devices & services → Add integration**. Then configure **Echo Dash Builder** there.

The backend integration stores the DashCast key securely as a password-protected configuration entry. The dashboard package contains only the frontend bundle and no credentials.
