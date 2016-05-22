1) random() 함수

``` .actionscript
public static function random(minimum : Number = 0, maximum : Number = 0, roundTolnerval : Number = 1) : Number
{
	_minimum = minimum;
	_maximum = maximum;
	_roundTolnerval = roundTolnerval;
			
	return (minimum != 0 || maximum != 0) ? original() : section();	
}

private static function section():Number
{
	return Math.random();
}

private static function original():Number
{
	if(_minimum > _maximum)
	{
		var tmp : Number = _minimum;
		_minimum = _maximum;
		_maximum = tmp;
	}
			
	var nDeltaRange : Number = (_maximum - _minimum) + (1 * _roundTolnerval);
	var nRandomNumber : Number = Math.random() * nDeltaRange;
	nRandomNumber += _minimum;
	
	return Math.floor(nRandomNumber / _roundTolnerval) * _roundTolnerval;
}

* 게임내 확률 조절을 위해 랜덤 수를 출력하는 함수
* public static function random(minimum : Number = 0, maximum : Number = 0, roundTolnerval : Number = 1)
* 작은수, 큰수, 각 숫자의 사이값을 입력 받아 그에 맞는 랜덤 수를 출력
```

***

2) shuffle() 

``` .actionscript
public static function shuffle(randomArray : Array, maxNum : Number) : Array
{
	_randomArray = randomArray;
			
	var n :Number;
	var nTmp : Number;
			
	for(var i : Number = maxNum-1; i >= 0; --i)
	{
		n = random(0,4,1);
		nTmp = _randomArray[i];
		_randomArray[i] = _randomArray[n];
		_randomArray[n] = nTmp;
	}
			
	return _randomArray;
}

* 배열을 입력 받아 배열의 인덱스를 랜덤하게 섞는 함수
```