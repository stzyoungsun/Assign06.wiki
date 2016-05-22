1) Setting  
* GameSetting : 전체적인 게임 관련 부분을 세팅하는 클래스
* RoundSetting : 게임 각각의 라운드를 세팅하는 클래스

***

2) 로드

``` .actionscript
/** 
 * 세팅 값을 파일 로드 하여 object 객체에 저장합니다.
 */		
public function gameSettingInit() : void
{
	var stream : FileStream = new FileStream();
	var path:File = File.applicationStorageDirectory.resolvePath( "data/" + _userName + "_Game.xml" );
	var xmlData : String;
	if(path.exists)
	{
		stream.open(path,FileMode.READ);
		xmlData = stream.readMultiByte(stream.bytesAvailable,"utf-8");
		if(xmlData == "null")
		{
			_roundStateArray = json.JSON.decode(TextureManager.getInstance().xmlDictionary["Game.xml"]);
		}
		else _roundStateArray = json.JSON.decode(xmlData);
	}
	else
	{
		_roundStateArray = json.JSON.decode(TextureManager.getInstance().xmlDictionary["Game.xml"]);
	}
			
	_vibration = true;
	_bgm = true;
	_effectSound = true;
}

* Json 양식으로 적혀있는 xml을 Setting Object에 저장
* 싱클톤으로 되어 있는 고유의 객체를 이용하여 게임 및 라운드를 세팅
* 각각의 유저네임에 따라 xml을 로드
```

***

3) 저장

``` .actionscript
/** 
 * object 객체를 파일에 JSON 형태로 저장합니다.
 */		
public function saveSetting() : void
{
	if(_userName == "") return;
			
	var save : String = json.JSON.encode(_roundStateArray);
			
	var pattern : RegExp = /}/g;
	save = save.replace(pattern,"}\n");
			
	var path:File = File.applicationStorageDirectory.resolvePath("data/" + _userName + "_Game.xml" );
	var fileStream : FileStream = new FileStream();
	fileStream.open(path, FileMode.WRITE);
	fileStream.writeUTFBytes(save);
			
	path = File.applicationStorageDirectory.resolvePath("data/current_user.data");
	fileStream.open(path, FileMode.WRITE);
	fileStream.writeUTFBytes(_userName);
	fileStream.close();
}

* 유저 네임을 접두어로 xml 형태로 저장
```

