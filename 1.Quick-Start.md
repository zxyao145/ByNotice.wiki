1. Install ByNotice from [nuget](https://www.nuget.org/packages/ByNotice/)
```powershell
Install-Package ByNotice
```
2. Add css to the html.

```html
<link rel="stylesheet" href="/_content/ByNotice/bynotice.css" />
```
3. Add namespace declaration in "_Imports.razor".
```c#
@using ByNotice
```
4. Add component "Notice" in "MainLayout.razor" (or whatever you want to use).
``` html
<Notice />
```
5. notify a message
```c#
await Notice.Instance.NotifyAsync(new NoticeOption()
{
    Message = "here is the message",
    Title = "here is tite"
});
```

Then you can see a notification show in the top right corner of the screen.