- 특정 비트맵 데이터를 2의 배수 크기에 맞춰서 변형 후 flash.display3D.textures.Texture 객체에 업로드하는 메서드.
- 비트맵뿐만 아니라 같은 FwTexture로부터 FwTexture 객체를 생성할 수 있다.

1) empty Texture 생성 - 특정 크기를 갖고 있지만 비트맵 데이터는 아직 업로드되지 않은 상태의 flash.display3D.textures.Texture 객체를 반환한다.
``` .actionscript
public static function empty(width:Number, height:Number):FwTexture
{
	var painter:Painter = Framework.painter;
	var context:Context3D = painter.context;
			
	var originWidth:Number = width;
	var originHeight:Number = height;
	var textureWidth:Number = nextPowerOfTwo(width);
	var textureHeight:Number = nextPowerOfTwo(height);
	-> 2의 배수 크기로 맞춘다.

	var nativeTexture:Texture = context.createTexture(textureWidth, textureHeight, Context3DTextureFormat.BGRA, false);
	-> Texture 생성
	return new SubTexture(nativeTexture, null, new Rectangle(0, 0, originWidth, originHeight), new Rectangle(0, 0, textureWidth, textureHeight));
}

/**
 * v의 값보다 크거나 같은 2의 제곱 수를 찾아 반환하는 메서드 
 * @param v - 검색하려는 데이터
 * @return v보다 크거나 같은 2의 제곱 수
 */
public static function nextPowerOfTwo(v:uint): uint
{
	v--;
	v |= v >> 1;
	v |= v >> 2;
	v |= v >> 4;
	v |= v >> 8;
	v |= v >> 16;
	v++;
	return v;
}
```

2) 비트맵 데이터로부터 객체 생성
``` .actionscript
public static function fromBitmapData(data:BitmapData):FwTexture
{
	var texture:FwTexture = FwTexture.empty(data.width, data.height);
			
	if(data.width != texture.width || data.height != texture.height)
	{
		var powerOfTwoBimtapData:BitmapData = new BitmapData(texture.width, texture.height, true, 0x0);
		-> 비트맵데이터 객체를 2의 배수에 맞춰서 새로 생성한다.
		powerOfTwoBimtapData.copyPixels(data, data.rect, S_POINT);
		-> data 객체의 픽셀 데이터를 2의 배수 크기에 맞춰 생성한 비트맵 데이터 객체에 입력한다.
		data = powerOfTwoBimtapData;
	}
			
	texture.baseTexture.uploadFromBitmapData(data);
	-> 텍스쳐에 비트맵데이터 업로드
	return texture;
}
```

3) FwTexture로부터 객체 생성
``` .actionscript
public static function fromTexture(texture:FwTexture, region:Rectangle):FwTexture
{
	return new SubTexture(texture.baseTexture, texture, region, new Rectangle(0, 0, texture.width, texture.height));
	-> region 범위의 크기에 맞춰진 텍스쳐를 반환한다
}
```

4) SubTexture 클래스 - flash.display3D.textures.Texture 객체와 해당 객체가 나타낼 UV 좌표 정보를 설정하는  클래스
``` .actionscript
public function SubTexture(baseTexture:Texture, parent:FwTexture, region:Rectangle, textureRegion:Rectangle)
{
	_baseTexture = baseTexture;
	_parent = parent;
	_region = region;
			
	_uvRegion = new Rectangle(
		region.x / textureRegion.width,
		region.y / textureRegion.height,
		region.width / textureRegion.width,
		region.height / textureRegion.height
	);
	-> UV 범위 설정
}
```