Transcribed from https://www.youtube.com/watch?v=bJLw6GdOAak

Also, assuming you're running this from windows.

# Clone the Repo

https://github.com/MidLevel/MLAPI.Relay

Clone this repo locally

# Install deps

You will need visual studio 2017 (or 2019 maybe?) [Download 2019](https://visualstudio.microsoft.com/downloads/)

Then, make sure you download [.NET core 2.2](https://dotnet.microsoft.com/download/dotnet-core/2.0) and [.NET SDK 2.2](https://dotnet.microsoft.com/download/visual-studio-sdks)

# Build the MLAPI.Relay

1. Go to the repo dir
2. Click on MLAPI.RElay.sln
3. In Solution Explorer on the right, right click "MLAPI.Relay" -> Build
4. Choose UNET and MLAPI in the subsequent menus

# Copy Libs to the Run Dir

For some reason this isn't part of the build instructions.

1. Go to `MLAPI.Relay\Libs` folder from the root of the project
2. Copy all of the files here to `MLAPI.Relay\bin\Debug\netcoreapp2.*` from the root of the project (Name of the netcoreapp dir may be different for you)
3. Now run the project from the top of the Visual Studio menu in the top bar (Should look like a green play button like `> MLAPI.Relay`)

# Understand how to configure your unity project

The server will advertise on all IP addresses on your machine using port 8888, meaning the following IPs will work:

- `127.0.0.1:8888`
- `192.168.0.1:8888` Or whatever your networked IP address is

If you want to port forward from a public IP address outside your NAT, please go to your firewall and port forward from an external IP and port to your networked IP address at port 8888. And make sure your windows firewall rules accept traffic from this port as well.

Then use the following configuration for your unity instances under the NetworkingManager:

## Server 
Connect Address: your public IP address

Connect Port: 7777

Server Listen Port: 7777

## Client
Connect Address: your public IP address

Connect Port: 7777

Under Network Mode: 

Is Host: Unchecked

## For both
Use MLAPI Relay: Checked

MLAPI Relay Address: your public IP address

MLAPI Relay Port: Whatever your external port forwarding port is on your firewall