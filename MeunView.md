1) 배경 화면
``` .actionscript
public class PrevLoadImage
	{
		[Embed(source="../../menuView.png")]
		public static const MENUVIEW:Class;
		
		[Embed(source="../../loading_gauge.png")]
		public static const LOADING_GAUGE:Class;
		
		[Embed(source="../../panda.png")]
		public static const ICON:Class;
		
		[Embed(source="../../loading_gauge.xml", mimeType="application/octet-stream")]
		public static const LOADING_XML:Class;
	
		public function PrevLoadImage()	{ throw new Error("Abstract Class"); }
	}

* 로딩 전 리소스를 불러와서 메뉴에 이미지를 출력합니다.

```
![1] (https://raw.githubusercontent.com/stzyoungsun/Assign06/master/src/menuView.png)

* 저작권 SundayToz
* 애사심을 담아 애니팡2의 리소스를 슈팅월드로 변경

***

2) 로딩

``` .actionscript  

private function onProgress(progressCount : Number) : void
	{
		//Note @유영선 각각 상태 카운터에 따라 로딩 이미지를 설정
		if(progressCount == 60)
		{
			_loadingImage.texture = _loadingGaugeTexture.subTextures[60];
			_loadingImage.width = Framework.viewport.width / 2;
			_loadingImage.height = Framework.viewport.height / 20;
			Framework.current.render();
		}
		else
		{
			_loadingImage.texture = _loadingGaugeTexture.subTextures[90];
			_loadingImage.width = Framework.viewport.width / 2;
			_loadingImage.height = Framework.viewport.height / 20;
			Framework.current.render();
		}
			
		_loadingImage.width = Framework.viewport.width / 2;
		_loadingImage.height = Framework.viewport.height / 20;
	}

* 리소스 로더의 완료 개수의 따라 Progress바로 표현

```

***

3) 로그인

``` .actionscript
public function statusHandle(event:StatusEvent):void
{
	if((event.level as String) == "INPUT_ID")
	{
		dispatchEvent(new StatusEvent("INPUT_ID", false, false, event.code, event.level));
	}
	else if((event.level as String) == "eventCode")
	{
		_drawSprite(event.level as String);
	}
}

* Ane를 활용하여 로그인시 안드로이드 KeyBorad 이용

* Ane를 통하여 ID를 입력 받고 입력 받은 값을 다시 air로 전송

GameSetting.Class
var path:File = File.applicationStorageDirectory.resolvePath( "data/" + _userName + "_Game.xml" );

* 유저 ID를 이용하여 GameSetting의 xml를 생성

* 생성된 xml를 이용하여 유저의 활동 내역 저장 후 같은 유저 로그인시 다시 그 xml로 로드 (자세한 내용 Setting 부분에서)
```