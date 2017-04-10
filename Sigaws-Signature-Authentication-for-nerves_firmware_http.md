# AWS Signature Authentication for nerves_firmware_http

This fork of `nerves_firmware_http` shows how to enable AWS Signature Authentication in the Cowboy based HTTP micro-service.

The changes are here:

<https://github.com/handnot2/nerves_firmware_http/commit/7eddd2f6a12d03111fd2d60b982fd140dc465a4c>

### Configuration to turn on signature authentication

Edit `config/config.exs` or `config/dev.exs` and add the following:

```
config :nerves_firmware_http, secret: "you-secret-goes-here"
```

Without this secret setting, the HTTP micro service will run without any signature authentication protection.

### Using a Python AWS CLI to sign and upload Nerves Firmware

We will use the `awscurl` CLI tool for sending the signed upload request. Follow these instructions to set it up on your development system. Make a note of the IP address of the system running the firmware upload HTTP service.

#### Script for Uploading

Here is the `awscurl` command we will be using. Save this in `upload_fw.sh` file. Chmod this file (`chmod +x upload_fw.sh`).

```sh
NERVES_IP=172.17.0.2 # replace this with the correct value
ACCESS_KEY="admin"

FIRMWARE_FILE="$1"
SECRET_KEY="$2"

awscurl --region nerves --service fw-update \
  http://${NERVES_IP}:8988/firmware \
  -H 'Content-Type: application/x-firmware' \
  -X POST --data @${FIRMWARE_FILE} \
  --access_key ${ACCESS_KEY} \
  --secret_key ${SECRET_KEY}
```

#### Install AWSCurl

Let us now setup in a Python virtualenv.
 
```sh
sudo -H pip install virtualenv
virtualenv nerves_venv
source nerves_venv/bin/activate
pip install git+https://github.com/tamast/awscurl
```

#### Try it out!

```sh
./upload_fw.sh firmware-file-path secret-set-in-config-file
```
