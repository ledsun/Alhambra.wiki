## dllを作成

releaseビルドで作成します。

## Command-Line Utilityを使います。
### pack
```
nuget pack
```

### push
```
nuget setApiKey YOPUR_API_KEY  -Source nuget.org
nuget push Alhambra.0.0.xx.nupkg -Source nuget.org
```

----

## Package Explorerを使います。
http://docs.nuget.org/docs/creating-packages/using-a-gui-to-build-packages

## Edit Package Metadata

* Id:Alhambra
* Version:0.0.2
* Title:Alhambra DBHelper
* Authors:ledsun
* Project Url:https://github.com/ledsun/Alhambra
* License Url:http://www.opensource.org/licenses/MIT
* Summary:Alhambra is DBHelper, but Not O/R Mapper.
* Description:Alhambra helps open/close DB connections, mapping types between .Net and DB, making sql statement strings.
* Langage:ja-JP
* Dependencies:NUnit 2.5.10.11092
* Package Contents:lib > Mikako.dll

![Screeen Shot](https://public.blu.livefilestore.com/y1pVyyt8TtJiK4Hs5I1Mt2IYU8Hh_ZQSbXHL5GutS7T7TGDBkJQmii0tJ6tFIQb80PEdAtqxi7Nld6UHgNfjyDBuQ/Nuget%20Package%20Explorer%20Screen%20Shot.png?psid=1)

## Save

保存しないと発行できないのでとりあず保存する

## Publish

Use the v1 protocol this url. のチェックを外す