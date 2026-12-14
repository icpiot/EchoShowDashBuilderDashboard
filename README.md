# Echo Show Dash Builder Dashboard

This repository contains the Lovelace dashboard frontend for Echo Show Dash Builder.

![Echo Show Dash Builder](icon.png)

## Installation

1. In Home Assistant, open **Settings → Devices & services → Add integration**.
2. Open **Home Assistant Marketplace**, choose **Add from link**, and enter:
   `https://github.com/icpiot/EchoShowDashBuilderDashboard`
3. Select **Dashboard**, add the repository, then install it from Marketplace.
4. Keep the **Echo Dash Builder** integration installed separately for configuration and services.

The backend integration stores the DashCast key securely as a password-protected configuration entry. The dashboard package contains only the frontend bundle and no credentials.
