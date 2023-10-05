Welcome to the webzen wiki! In this wiki there are gonna be tutorials, API and some docs.

## General Setup

### Everything needed
Webzen doesnt need anything except Go version that is higher that 1.18. There is no C compiler or anything needed, but we recommend wasmserve to quickly run your code. Also you need to have a Go module in your directory to use this. Create a go module using this command:
```bash
go mod init example.com
```

Change the example.com to your own package name or url (like Github).

### Getting the Go package
Wenzen is an ordinary go package, so you can get it using this command:
```bash
go get https://github.com/dimkauzh/webzen
```

## About webzen
Webzen is a Go Game Engine that targets WebAssembly, enabling you to build web applications with Go. It helps you build ui's in the web and render things easy and fast. This project leverages `syscall/js` to interact with the JavaScript runtime in the browser.
