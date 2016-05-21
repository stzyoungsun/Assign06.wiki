- 스프라이트 시트 텍스쳐와 XML 데이터를 이용해 SubTexture 클래스를 생성하여 관리하는 클래스

1) XML 파싱 및 서브 텍스쳐 생성
``` .actionscript
/**
 * 아틀라스 XML 데이터에 담긴 정보를 파싱한 후 그 데이터로 서브텍스쳐를 생성하는 메서드
 * @param atlasXml - 서브텍스쳐의 정보가 담긴 XML 객체
 */
private function parseAtlasXml(atlasXml:XML):void
{
	for(var i:int = 0; i < atlasXml.child("SubTexture").length(); i++)
	{
			var name:String = atlasXml.child("SubTexture")[i].attribute("name");
		var x:Number = parseFloat(atlasXml.child("SubTexture")[i].attribute("x"));
		var y:Number = parseFloat(atlasXml.child("SubTexture")[i].attribute("y"));
		var width:Number = parseFloat(atlasXml.child("SubTexture")[i].attribute("width"));
		var height:Number = parseFloat(atlasXml.child("SubTexture")[i].attribute("height"));
				
		var region:Rectangle = new Rectangle(x, y, width, height);
		_subTextureDictionary[name] = FwTexture.fromTexture(_baseTexture, region);
	}
}
```