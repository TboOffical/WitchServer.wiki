## The ```witch.json``` file

Witch.json is the file that is created for the witch server<br>
to know what routes go to which files

So now instead of going to ```/route.html``` you could make a entry in ```witch.json``` that says

```
//witch.json
{
  "/route": "file.html"
}
```

Than whenever ```/route``` is accessed, witch will serve ```file.html```