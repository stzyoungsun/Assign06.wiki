- 프레임워크에서 생성된 객체들을 화면에 출력할 수 있도록 지원하는 클래스
- Stage3D의 직교좌표를 투영행렬을 적용시켜 객체의 위치를 편리하게 나타내도록 한다
- 각 객체들의 변환행렬을 관리하여 각 객체들이 글로벌 좌표가 아닌 로컬 좌표를 사용해도 제대로 출력되도록 한다
- 디스플레이 객체들을 배칭하도록 한다
- 쉐이더 프로그램을 관리한다

1) 쉐이더 프로그램 생성
``` .actionscript
private function createImageProgram():void
{
	var vertexProgram:ByteArray;
	var fragmentProgram:ByteArray;
			
	_assembler.assemble(
		Context3DProgramType.VERTEX,
		"m44 op, va0, vc0		\n" +	// 위치 값 연산
		"mov v1, va1		 	\n"	// UV 값을 Fragment 프로그램으로 넘김
	);
	vertexProgram = _assembler.agalcode;
			
	_assembler.assemble(
		Context3DProgramType.FRAGMENT,
		"tex ft1, v1, fs1 <2d, linear, mipnone, clamp>	\n" +	// 텍스쳐 적용
		"mul ft2, ft1, fc0				\n" +	// 알파값 적용
		"mov oc ft2					\n"	// 출력
	);
	fragmentProgram = _assembler.agalcode;
			
	_imageProgram = _context.createProgram();	// 프로그램 생성
	_imageProgram.upload(vertexProgram, fragmentProgram);	// 쉐이더 코드 업로드
}
```

2) 투영행렬 생성
``` .actionscript
public function setOrthographicProjection(width:Number, height:Number, near:Number=-1.0, far:Number=1.0):void 
{ 
	var coords:Vector.<Number> = new <Number>[ 
		2.0/width, 0.0, 0.0, 0.0, 
		0.0, -2.0/height, 0.0, 0.0, 
		0.0, 0.0, -2.0/(far-near), 0.0, 
		-1.0, 1.0, -(far+near)/(far-near), 1.0 
	]; 
	_projectionMatrix3D.copyRawDataFrom(coords);
}
```

3) 변환 행렬 설정
``` .actionscript
public function prependMatrix(base:Matrix, prep:Matrix):void
{
	base.setTo(base.a * prep.a + base.c * prep.b,
		base.b * prep.a + base.d * prep.b,
		base.a * prep.c + base.c * prep.d,
		base.b * prep.c + base.d * prep.d,
		base.tx + base.a * prep.tx + base.c * prep.ty,
		base.ty + base.b * prep.tx + base.d * prep.ty);
}
* base 행렬에 prep 행렬을 덧붙인다

public function transformMatrix(object:DisplayObject):void
{
	prependMatrix(_modelViewMatrix, object.transformationMatrix);
}
* _modelViewMatrix 매트릭스에 디스플레이 오브젝트의 변형행렬을 prepend한다
		
public function pushMatrix():void
{
	if (_matrixStack.length < _matrixStackSize + 1)
		_matrixStack.push(new Matrix());
			
	_matrixStack[int(_matrixStackSize++)].copyFrom(_modelViewMatrix);
}
* _matrixStack 벡터에 매트릭스 객체를 입력한 후 _modelViewMatrix의 데이터를 복사해 넣는다.

public function popMatrix():void
{
	_modelViewMatrix.copyFrom(_matrixStack[int(--_matrixStackSize)]);
}
* _matrixStack 벡터에 입력된 매트릭스를 가져오면서 _modelViewMatrix에 복사해 넣는다.
	
public function resetMatrix():void
{
	_matrixStackSize = 0;
	loadIdentity();
}
* 매트릭스 스택 사이즈를 0으로 초기화시키고, 모델뷰 행렬을 초기화시키는 메서드를 호출한다.

public function loadIdentity():void
{
	_modelViewMatrix.identity();
	_modelViewMatrix3D.identity();
}
* 모델뷰 행렬을 초기화시킨다.

public function convertTo3D(matrix:Matrix, resultMatrix:Matrix3D=null):Matrix3D
{
	if (resultMatrix == null) resultMatrix = new Matrix3D();
			
	_sRawData[ 0] = matrix.a;
	_sRawData[ 1] = matrix.b;
	_sRawData[ 4] = matrix.c;
	_sRawData[ 5] = matrix.d;
	_sRawData[12] = matrix.tx;
	_sRawData[13] = matrix.ty;
			
	resultMatrix.copyRawDataFrom(_sRawData);
	return resultMatrix;
}
* 2D 행렬을 3D 행렬로 변환시키는 메서드

public function get mvpMatrix3D():Matrix3D
{
	_mvpMatrix3D.copyFrom(_projectionMatrix3D);
	_mvpMatrix3D.prepend(_modelViewMatrix3D);
	_mvpMatrix3D.prepend(convertTo3D(_modelViewMatrix, _sMatrix3D));
	
	return _mvpMatrix3D;
}
* 3D 형태의 모델뷰 행렬을 반환하는 메서드
```

4) 배칭 관리
``` .actionscript
public function batch(quad:Quad, texture:FwTexture=null):void
{
	if(_quadBatchVector[_currentQuadBatchID].isStateChange(texture)) -> Quad 객체가 현재 배칭이 가능한지 검사
	{
		finishQuadBatch(); -> 배칭이 불가능하면 현재 배치를 렌더링
	}
			
	_quadBatchVector[_currentQuadBatchID].addBatch(quad, texture, _modelViewMatrix); -> 배칭
}
* 
		
public function finishQuadBatch():void
{
	var currentBatch:QuadBatch = _quadBatchVector[_currentQuadBatchID];
			
	if(currentBatch.numQuads != 0)
	{
		currentBatch.render(_projectionMatrix3D); -> 배칭을 위해 모아진 버텍스 데이터를 렌더링
		currentBatch.reset(); -> QuadBatch 데이터 초기화
		_currentQuadBatchID++; -> QuadBatch ID 값 증가
				
		if(_quadBatchVector.length <= _currentQuadBatchID) -> 현재 QuadBatch ID 값이 QuadBatch Vector의 크기와 비교
		{
			_quadBatchVector.push(new QuadBatch()); -> 새로운 QuadBatch 생성 후 벡터에 입력
		}
	}
}
		
public function nextFrame():void
{
	_drawCount = 0;
	_currentQuadBatchID = 0;
}
* Framework 클래스의 render 메서드에서 매번 호출되는 메서드. 드로우카운트와 BatchID를 0으로 초기화한다
```