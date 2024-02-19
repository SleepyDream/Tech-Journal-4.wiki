* Use mgmnt01 to access a web browser to copy paste into putty (Right click to paste)
* docker compose up -d is the command to use a compose.yaml to create a docker container with an image in the file
* For netplan, edit /etc/neplan/00-installer-config.yaml
* addresses:
    - 10.0.5.x/24
  gateway4: 10.0.5.2
  nameservers:
    addresses:
      - 10.0.5.5
    search:
      - reece.local
* YAML is very picky, use copy paste whenever possible
* Look into docker images for other uses