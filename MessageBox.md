1) 메세지 박스 특징  
* 모든 게임에 메세지 박스에 활용
* 글자가 길면 자동으로 개행
* 생성시 화면 중간에 자동으로 이동
* OK 버튼과 Cancle 버튼의 생성

***

2) 자동 개행

``` .actionscript
// 메시지의 문자열의 길이가 maxLength보다 크면 메시지 문자열을 maxLength의 크기만큼 나눈 후 나눈 문자열의 끝에 개행문자를 덧붙여준다.
	if(maxLength < systemMessage.length)
	{
		// 반복할 횟수 지정
		var count:int = Math.ceil(systemMessage.length / maxLength);
		// 개행처리된 문자열들이 저장될 변수
		var newLineTreatedString:String = "";
				
		while(count != 0)
		{
			// 0 ~ maxLength만큼 자른 문자열에 개행문자를 더한 후 newLineTreatedString에 더함 
			newLineTreatedString += systemMessage.substring(0, maxLength) + "\n";
			// maxLength 이후부터 끝까지 문자열을 자른 후 대입
			systemMessage = systemMessage.substring(maxLength, systemMessage.length);
			count--;
		}
				
		systemMessage = newLineTreatedString;
	}

* 글자의 개수가 특정 개수를 넘어가면 자동 개행되는 시스템
```

***

3) OK, Cancle 버튼

``` .actionscript
switch(button)
{
	case _okBtn:
		if(_okFunction != null) _okFunction();
		break;
	case _cancelBtn:
	case _closeBtn:
		if(_cancelFunction != null) _cancelFunction();
		break;
}

* 버튼 클릭시 사용자가 매개변수로 입력한 함수로 콜백
```