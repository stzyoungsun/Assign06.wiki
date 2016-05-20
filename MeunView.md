1) 배경 화면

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

```