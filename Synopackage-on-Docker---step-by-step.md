This is an instruction **How to install synopackage on your own Synology's DSM.**

## Prerequisites
* DSM device with Intel processor (this is the requirement for the Docker package)
* Installed package Docker

## Instruction
### Download image
![02_docker_image](https://user-images.githubusercontent.com/1598139/71932317-ee8cfe00-319f-11ea-8aa8-00f511e20fc2.png)
1. Go to "Registry" tab
2. Type "synopackage_dotnet" and click search
3. Choose the right image
4. Click "Download" button
### The image - prepare to run
![03_docker_image_downloaded](https://user-images.githubusercontent.com/1598139/71932802-eaadab80-31a0-11ea-998d-b817a6c9b344.png)
1. Go to "Image" registry & wait for download complete
2. Click on the downloaded image
3. Click "Launch" button
4. Choose tag (screen below)  - see [which tag to choose](wiki)?

![03_docker_launch_choose_tag](https://user-images.githubusercontent.com/1598139/72011648-97982f00-325a-11ea-8a47-3e3fbf7f62a6.png)
### Launch wizard (step 1)
![04_docker_launch_container](https://user-images.githubusercontent.com/1598139/72011908-142b0d80-325b-11ea-8234-aa2367259fb7.png)
1. Type the name of container, i.e. "synopackage"
2. Click "Advanced settings" button
### Launch wizard (step 2 - auto-restart)
![05_docker_advanced_settings](https://user-images.githubusercontent.com/1598139/72012238-e1354980-325b-11ea-9013-300cbea0a130.png)
1. (Optional) if you wish to auto-restart (after restart the device) you may check "Enable auto-restart"
### Launch wizard (step 3 - volume)
Here you can map application cache folder to your folder located in DSM shared folder. This is very useful if you plan to update docker image of synopackage in the future, because application will not download icons twice. It will be done just once.

![06_docker_volume](https://user-images.githubusercontent.com/1598139/72012250-e7c3c100-325b-11ea-8576-5bc754e30766.png)

1. Click "Add folder" button

![07_docker_volume_create_folder](https://user-images.githubusercontent.com/1598139/72012756-c9aa9080-325c-11ea-8838-3abcc85788f2.png)

1. Choose "docker" shared folder
2. Type your volume name, i.e. "synopackage_cache"
3. Click "Ok" button
4. Click "Select" button

### Launch wizard (step 3 - port settings)
![08_docker_port_settings](https://user-images.githubusercontent.com/1598139/72013143-9caaad80-325d-11ea-82d1-b52fa6c66fe6.png)

1. Type port, on which the app will be visible on your NAS, i.e. 8080



TBC...

