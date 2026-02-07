# Step-by-Step Guide to Deploy a Golang ApplicationStep By Step Deploy App Golang
This guide explains how to build a Golang application locally and deploy it to a remote Linux server.

## 1. Build the Golang Application
### basic build
If you are building on the same OS as the server:
```bash
go build -o app
```
This command:
- Compiles the Go application
- Produces a binary file named app

### Cross-compile for Linux server (recommended)
If your server is Linux and you are building from Windows or macOS:
```bash
GOOS=linux GOARCH=amd64 go build -o app
```
Explanation:
- ```GOOS=linux``` → target operating system
- ```GOARCH=amd64``` → target CPU architecture
- ```-o app``` → output binary name

## 2. Upload the Binary to the Server
Use scp (secure copy) to upload the compiled binary.
```bash
scp C:\Users\YourUser\Documents\file.sh user@192.168.1.100:/home/username/app
```
Explanation:
- ```C:\Users\YourUser\Documents\file.sh``` → local binary file
- ```username@192.168.1.100``` → SSH user and server IP
- ```/home/username/app``` → destination directory on the server

## 3. Access the Remote Server
Login to the server via SSH:
```bash
ssh username@192.168.1.1
```
Enter your password when prompted.

## 4. Navigate to the Application Directory
```bash
cd /home/username/app
```
Make sure the binary exists:
```bash
ls -l
```

## 5. Give Execute Permission to the Binary
Linux requires execute permission to run binary files:
```bash
chmod +x app
```
Check permission:
```bash
ls -l app
```
You should see x in the permission flags.

## 6. Run the Golang Application
```bash
./app
```
If the application starts successfully, your deployment works 🎉 

## 7. (Optional but Recommended) Run App in Background
To keep the app running after SSH disconnect:
```bash
nohup ./app &
```
Or using screen / tmux::
```bash
screen
./app
```
Detach with:
```bash
Ctrl + A + D
```
## 8. (Optional) Use Environment Variables
If your app uses environment variables:
```bash
export APP_PORT=8080
export DB_HOST=localhost
./app
```
Or load from ```.env``` file using tools like godotenv.






