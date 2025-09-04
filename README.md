# What does it do?
Goes to the NVIDA website and downloads the drivers for my installed graphics card. Eventually will select\ my desired settings in the Nvidia GUI that pops up and installs said driver.
# How does it do this?
## General Info
Language
- Python
IDE
- Visual Studio Code
Libraries (running list/ideas)
- beautiful soup 4
- scrapy
- selenium

## Steps v1
- Go to Nvidia drivers site: https://www.nvidia.com/en-us/drivers/
- Plug in my graphics card information into the search: 
	- Series ("IdentifyGpuSeries-Modal") = GeForce
	- Search "manualSearch-1" = GeForce RTX 40 Series'
	- Search "manualSearch-2" = NVIDIA GeForce RTX 4060
	- Search "manualSearch-4" = Windows 11
	- Search "manualSearch-5" =  English (US)
- Click/Access Find the Driver
- Read the driver version "ddVersion_td"
- Compare driver version to currently installed version and check if it needs to update. If update is necessary continue, otherwise don't
- Download Game ready version driver "btn-text"
- Launches download exe driver file
- STOP

## Additional Ideas
In future versions I would like the program to make selections within the NVIDIA GUI so that it is completely hands off.
I would also like to explore what is possible with the NVIDA download and see in what ways I can break it down to further limit user interaction
