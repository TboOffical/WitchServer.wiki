In this section, you will find information about 

* WBA operation
* WBA functions
* WBA Tutorials

# My First WBA Script
## What is WBA
WBA is a framework that allows you to add logic to your Witch apps. 

## Getting Started
Before starting you might want to learn A little bit of golang, this guide won't explain the details of the code.
In this guide, you will learn how to create your very first WBA app. Let's get started!<br>

1) The first thing we will need to do is to download the latest version on the witch server that supports WBA. At the time of writing this, the latest WBA-supported version is 1.2.6
2) Then after it is downloaded move it into a new folder that we will use for this guide. I'm calling my folder FirstWBA. 
3) In the folder create a file with a .wba extension. It can be called whatever you want. I will call my file test.wba. 
4) Open the file in your editor of choice, I will use Visual Studio Code, But notepad works just fine.
5) Add some go to the file to print out the date. Don't include ```package main``` statement. Witch takes care of that? 
```go
import(
	"fmt"
	"time"
)

func main(){
	
	if request_type() == request_get {
		fmt.Println("<h1>This is a test of the WBA System</h1>")
		dt := time.Now()
    	        fmt.Println("Current date and time is: ", dt.String())
	}
}
```
6) Create a witch.json file in your folder and add the following contents (make sure to replace the fields with your own values)
```json
{
    "/<your-route>" : "<your-wba-file>.wba"
}
```
7) Now comes the moment of truth. Run your witch server and visit your route. Do you see the date?

If you need any help with setting up WBA. Make sure to post about it in the discussions tab so someone can help you ;) 


# WBA Functions and Constants

### (func) request_type
Usage: ```request_type()``` <br>
Returns:  One of the Request Types<br>
**Example** ↴
``` go
if request_type() == request_get {
	fmt.Println("test")
}
```

### (consts) Request Types
```request_get``` : string("get")<br>
```request_post``` : string("post")<br>
```request_unkown``` : string("unknown")<br>

