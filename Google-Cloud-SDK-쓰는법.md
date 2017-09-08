구글 클라우드 SDK 사용법입니다. 당분간은 빅쿼리용으로만 사용하겠지만

모델이 커지면 트레이닝도 온라인으로 진행할 수 있으니, 설치되어있으면 좋을 것 같습니다. 

1. [구글 클라우드 SDK](https://cloud.google.com/sdk/docs/)를 우선 설치합니다. 시키는대로 초기화 합니다.
2. `gcloud beta auth application-default login` 커맨드를 입력해서 본인의 컴퓨터를 등록합니다 .

파이썬에서 별도로 GCP 라이브러리를 사용하고 싶다면, 다음 커맨드를 따라합니다.   
[이 곳](https://cloud.google.com/bigquery/docs/reference/libraries)에서 다른 언어의 GCP 라이브러리도 볼 수 있습니다. 

**파이썬의 경우는 :**  
`pip install google-cloud-bigquery` 커맨드를 통해 GCP 패키지를 받을 수있습니다.  
[파이썬 라이브러리](https://googlecloudplatform.github.io/google-cloud-python/latest/bigquery/usage.html)에서 설명 참조하시면 됩니다. 