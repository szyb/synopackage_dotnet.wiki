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
![06_docker_volume](https://user-images.githubusercontent.com/1598139/72012250-e7c3c100-325b-11ea-8576-5bc754e30766.png)
Here you can map application cache folder to your folder located in DSM shared folder. This is very useful if you plan to update docker image of synopackage in the future


TBC...

