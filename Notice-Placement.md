Notifications are allowed to appear in four corners of the screen, You can control it through attribute **Placement** in NoticeOption, which is Is an enumeration type(**NoticePlacement**), It can change where notifications appear. NoticePlacement is defined as follows:
```c#
public enum NoticePlacement
{
    TopLeft = 0,
    TopRight = 1,
    BottomLeft = 2,
    BottomRight = 3
}
```
If you want the notifications show in the top left corner of the screen, you can use it like this:
```c#
await Notice.Instance.NotifyAsync(new NoticeOption()
{
    Placement = NoticePlacement.TopLeft,    
    ...    
});
```


