The docker image accepts different environment variables to specify your use case. 
Some of them are mandatory, without them the image will not run. Others are optional and allow for further customization. 
## Mandatory
```USERNAME```: Your Minecraft username. The user with this name automatically gets OP, it's also used to store your data.   
```PASSWORD```: An arbitrary password also used to store data.   
```DROPTOKEN```: Your data is stored in a Dropbox. You need to provide an API-Token to give the container access to your Dropbox.   

## Optional
```MINECRAFTVERSION```: The Minecraft version you want your server to use. Please be aware that not all plugins are available for all Minecraft versions. 