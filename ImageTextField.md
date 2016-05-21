- 화면에 지정된 텍스트를 출력해주는 클래스
- 비트맵 폰트를 사용하며, 사용자가 직접 아틀라스 텍스쳐를 지정할 수도 있다. 지정하지 않으면 프레임워크에서 제공하는 비트맵 폰트를 사용한다.
- 개행문자를 인식할 수 있으며, 개행문자가 있으면 줄을바꿔서 출력한다.

1) 텍스트 설정
``` .actionscript
/**
 * 텍스트 필드에 나타낼 텍스트를 설정하는 메서드
 * @param value - 출력할 텍스트 값
 */
public function set text(value:String):void
{
	var numChildren:Number = children.length;
	var textLength:Number = value.length;
	var currentIndex:Number = 0;
			
	// 현재 입력된 자식의 수가 텍스트의 길이를 넘으면 넘은만큼 자식을 제거
	if(numChildren > textLength )
	{
		removeChildren(textLength, numChildren, true);
		numChildren = textLength;
	}
			
	// 개행 문자를 구분하여 문자열을 배열로 나눔
	var stringArray:Array = value.split("\n");
			
	// 배열에 담긴 문자열에서 각 문자에 해당하는 텍스쳐로 이미지 객체 생성
	for(var i:int = 0; i < stringArray.length; i++)
	{
		for(var j:int = 0; j < stringArray[i].length; j++)
		{
			// 문자 하나 가져옴
			var character:String = stringArray[i].charAt(j);
					
			if(! _characterTextureDic[character + ".png"] && !_characterTextureDic["null.png"]) throw new Error("숫자 또는 알파벳만 가능합니다.");
					
			// 자식이 아예 없거나 현재 참조하는 문자의 인덱스가 기존 children Vector의 길이를 넘어서면 새로운 이미지 객체를 생성
			if(numChildren == 0 || numChildren <= currentIndex)
			{
				var image:Image;
						
				if(character == ' ') image = new Image(0, 0, _characterTextureDic["null.png"]);
				else image = new Image(0, 0, _characterTextureDic[character + ".png"]);
						
				image.width = _characterWidth;
				image.height = _characterHeight;
						
				addChild(image);
			}
			// 그렇지 않다면, 이미 생성된 자식의 텍스쳐를 변환
			else
			{
				image = children[currentIndex] as Image;
				if(character == ' ') image.texture = _characterTextureDic["null.png"];
				else image.texture = _characterTextureDic[character + ".png"];
			}
					
			image.x = this.x + _characterWidth * 0.75 * j;
			image.y = this.y + _characterHeight * i;
			// 현재 참조하는 인덱스 증가
			currentIndex++;
		}
	}
}
```