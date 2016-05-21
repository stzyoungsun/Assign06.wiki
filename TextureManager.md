- 프레임워크에서 사용될 텍스쳐와 아틀라스 XML 데이터를 관리한다
- 입력된 아틀라스 XML 데이터를 이용해 아틀라스 텍스쳐를 생성 후 관리한다
- 싱글턴패턴이 적용됨

1) 텍스쳐 추가
``` .actionscript
public function addTexture(textureName:String, texture:FwTexture):void
{
	if(_textureDictionary[textureName])
	{
		throw new Error(textureName + " already added to Texture manager.");
	}
	_textureDictionary[textureName] = texture;
}
```

2) 텍스쳐 제거
``` .actionscript
public function removeTexture(textureName:String):void
{
	if(_textureDictionary[textureName])
	{
		delete _textureDictionary[textureName];
	}
	else
	{
		throw new Error("Invalid texture name. Check your texture name");
	}
}
```

3) 아틀라스 텍스쳐 생성
``` .actionscript
public function createAtlasTexture():void
{
	if(_created)
	{
		return;
	}
			
	for(var textureName:String in _textureDictionary)
	{
		var xmlName:String = textureName.substring(0, textureName.lastIndexOf(".")) + ".xml";
		if(checkXml(xmlName))
		{
			_atlasTextureDictionary[textureName] = new AtlasTexture(_textureDictionary[textureName], _xmlDictionary[xmlName]);
		}
	}
}
```