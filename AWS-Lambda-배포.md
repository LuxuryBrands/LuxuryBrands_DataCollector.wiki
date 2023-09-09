## S3 업로드 함수

- [boto3.client("s3") `put_object()` vs `upload_file()`](https://www.learnaws.org/2022/08/22/boto3-s3-upload_file-vs-put-object/)

```
def upload_file_s3(bucket, file_name, data):
	encode_file = bytes(json.dumps(data).encode("UTF-8"))
	s3 = boto3.client("s3")
	try:
		s3.put_object(Bucket=bucket, Key=file_name, Body=encode_file)
		return True
	except:
		return False
```

## S3 파일 읽기 함수

```
def get_file_s3(bucket, object_key):
    return s3.get_object(Bucket=bucket, Key=object_key)["Body"].read().decode()

config = configparser.ConfigParser()
config.read_string(utils.get_file_s3(bucket=BUCKET, object_key=CONFIG_FILE))
```

## 배포

[종속 항목이 있는 .zip 배포 패키지 생성하여 Lambda 함수 실행](https://docs.aws.amazon.com/ko_kr/lambda/latest/dg/python-package.html#python-package-create-dependencies)

실행 코드와 패키지를 모두 압축하여, 이 압축파일을 기반으로 람다함수 실행.

1. `pip install`을 통해서 필요한 패키지들을 하나의 폴더에 설치
```
pip install --target ./package -r requirments.txt
```
2. 패키지가 설치된 폴더(package/)를 .zip으로 압축
3. 실제 동작 할 코드를 패키지가 포함된 폴더에 추가. (.zip에서 루트위치)
    - `lambda_function.py` 의 `lambda_handler` 함수가 엔트리포인트
```
def lambda_handler(event, context):
    pass
```

#### 아래와 같은 구조의 zip파일이 생성되어야 함
![image](https://github.com/LuxuryBrands/LuxuryBrands_DataCollector/assets/43870227/e5731a71-784f-4425-9579-cc8d68e87a1f)

<br>

## 스케줄링

EventBridge (CloudWatch Events)를 사용하여 스케줄링 트리거를 이용 가능

cron, rate 표현식을 사용해서 실행 주기 설정

- IG User Business Discovery : `cron(0 * * * ? *)`
- IG Hashtag Search / IG Hashtag : `cron(0/5 * * * ? *)`

<br>

## 미 해결 이슈 (Lambda 캐싱 이슈)

#### Lambda에서 S3의 파일을 읽을 때, 변경된 값으로 읽지 않는 현상
- S3에 적재된 configure.ini 파일을 변경하여도 1시간 단위의 작업에서는 변경이 반영되나, 5분 단위의 작업에서는 변경 안됨

→ 해결 못 하여 configure.ini 파일을 S3가 아닌, 패키지에 포함시켜 배포 함
→ 이후 패키징하지 않는 코드로 재현을 시도 해 보았으나 재현도 실패 함

### 의심

- 임시 스토리지
    - 함수는 /tmp 디렉터리의 로컬 스토리지에도 액세스할 수 있습니다. 디렉터리 콘텐츠는 실행 환경이 일시 중지되어도 그대로 유지되기 때문에 일시적인 캐시를 여러 호출에서 사용할 수 있습니다.

### 시도

- [medium - aws lambda caching issue](https://medium.com/tensult/aws-lambda-function-issues-with-global-variables-eb5785d4b876)
    - 전역변수가 캐싱되는 문제.
    - 전역변수에 선언되면 **함수컨테이너가 초기화**되거나 **람다함수가 업데이트** 될 때까지 캐시된 상태로 유지된다고 한다.
    - 전역변수에서 함수 내에서 호출하는 방식으로 수정 했으나 해결 X
        - 전역변수로 저장되는 값이 아니라, `configure.ini`파일 자체가 캐싱되는 듯 함

- [Do Amazon S3 or Lambda cache files or data by default? How to turn it off?](https://stackoverflow.com/questions/51683869/do-amazon-s3-or-lambda-cache-files-or-data-by-default-how-to-turn-it-off)
    - 람다 코드 실행 시 `/tmp` 폴더 비우기
    - 람다에서 파일 접근권한이 읽기 전용이라 실패

- 30분간 작업 자체를 정지한 뒤 다시 실행해도 파일 갱신 안됨