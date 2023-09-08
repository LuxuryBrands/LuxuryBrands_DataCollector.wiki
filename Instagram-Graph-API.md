Instagram 프로페셔널 계정(비즈니스 및 크리에이터 계정)에서 데이터에 액세스할 수 있도록 하는 Facebook graph API 엔드포인트의 컬렉션입니다.

API를 통해 미디어를 가져와서 게시하고, 미디어에 달린 댓글을 관리하고 답글을 달며, 다른 Instagram 사용자에게 @언급된 미디어를 식별하고, 해시태그가 포함된 미디어를 찾고, 다른 Instagram 비즈니스 및 크리에이터에 대한 기본 메타데이터와 지표를 가져올 수 있습니다.

# [Instagram Graph API Guides](https://developers.facebook.com/docs/instagram-api/guides)

## Usage
- Facebook 계정과 Instagram 계정
- 해당 계정에 연결된 Facebook 페이지
- 해당 Facebook 페이지에서 작업을 수행 할 수 있는 Facebook 개발자 계정
- 기본 설정이 구성된 상태의 등록된 Facebook 앱
- 인증 및 액세스 토큰 확보
- API 권한 추가

<br>

## API 제한사항
- 사용 제한에 도달하면 앱이 보내는 이후의 모든 요청이 실패하고 호출 수가 제한 미만으로 떨어질 정도로 시간이 충분히 결과할 때까지 API가 오류 코드를 반환합니다.
- `X-App-Usage` HTTP 헤더에서 앱이 얼마나 제한에 가까워졌는지, 제한에 도달한 경우 언제 호출을 다시 보낼 수 있는지 확인하세요.
- API요청 개인 사용자 앱 1당 시간 당 200회   
  `Calls within one hour = 200 * Number of Users`
    - business_discovery
    - hashtag_id search
- 해시태그 검색 7일간 30종류, 1일 당 4800회
    - hashtag search

#### X-App-Usage example
```
x-app-usage: {
    "call_count": 28,         //Percentage of calls made (1hours)
    "total_time": 25,         //Percentage of total time
    "total_cputime": 25       //Percentage of total CPU time
}
```

#### 사용 제한 에러
```
{
  "error": {
    "message": "(#4) Application request limit reached",
    "type": "OAuthException",
    "is_transient": true,
    "code": 4,
    "fbtrace_id": "Aw2xSO3J3ciUXoJLqVR_WpL"
  }
}
```

<br>

## [ACCESS TOKEN](https://developers.facebook.com/docs/facebook-login/guides/access-tokens)

#### 만료기한 체크
```
import requests
import datetime

def check_expire(access_token):
    """
    :return: YYYY-MM-DD hh:mm:ss
    """
    url = f"https://graph.facebook.com/v17.0/debug_token"

    params = {
        "input_token": access_token,
        "access_token": access_token,
    }

    res = requests.get(end_point, params=params)
    expires_at = res.json()["data"]["expires_at"]

    return datetime.datetime.fromtimestamp(expires_at)
```

#### 장기토큰으로 전환 (FB개발자 웹에서도 가능)
```
def token_exchange(CLIENT_ID, CLIENT_SECRET, access_token):
    """
    장기토큰으로 전환.
    앱 설정에서 클라이언트 ID, SECRET 확인 가능.
    """
    end_point = f"https://graph.facebook.com/v17.0/oauth/access_token"
    params = {
        "grant_type": "fb_exchange_token",
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
        "fb_exchange_token": access_token
    }
    res = requests.get(end_point, params=params)
    token = res.json()["access_token"]
    print(token)
    return token
```

#### [access token 에서 ig user id 얻는 방법](https://developers.facebook.com/docs/instagram-api/getting-started)
- step : `access token` → `facebook page id` → `instagram user id`
- facebook user id는 필요 없음
```
url = "https://graph.facebook.com/v17.0"
access_token = ""

res = requests.get(url + "/me/accounts",
                   params={"access_token":access_token})
fb_page_id = res.json()["data"][0]["id"]

res = requests.get(url + f"/{fb_page_id}",
                   params={"fields": "instagram_business_account", "access_token":access_token})
ig_user_id = res.json()["instagram_business_account"]["id"]
```

<br>

## 그 외 참고사항
- 없는 필드를 쿼리 날려도 에러는 나지 않고 표시만 안된다.
    - 다만 권한이 없는 필드를 쿼리날리면 에러.
    - field : username (o) → user_name / usename (x) 에러는 안남. 그러나 username이라는 값도 없음.

<br>

## [IG User Business Discovery](https://developers.facebook.com/docs/instagram-api/reference/ig-user/business_discovery)

#### Permissions: 
- [`instagram_basic`](https://developers.facebook.com/docs/permissions/reference/instagram_basic)
- [`instagram_manage_insights`](https://developers.facebook.com/docs/permissions/reference/instagram_manage_insights)
- [`pages_read_engagement`](https://developers.facebook.com/docs/permissions/reference/pages_read_engagement) or [`pages_show_list`](https://developers.facebook.com/docs/permissions/reference/pages_show_list)

#### curl:
```
GET https://graph.facebook.com/v17.0/<IG_USER_ID>?fields=business_discovery.username(<USERNAME>){id,username,name,profile_picture_url,followers_count,media_count,media{id,timestamp,caption,media_type,media_product_type,media_url,permalink,like_count,comments_count}}&access_token=<ACCESS_TOKEN>
```

#### python:
```
IG_USER_ID = ""
ACCESS_TOKEN = ""
username = ""  # hermes

url = f"https://graph.facebook.com/v17.0/{IG_USER_ID}"

params = {
    "fields": "business_discovery.username({username}){fields}" \
        .format(
            username=user_name,
            fields="{id,username,name,profile_picture_url,followers_count,media_count,media{id,timestamp,caption,media_type,media_product_type,media_url,permalink,like_count,comments_count}}"
        ),
    "access_token": ACCESS_TOKEN,
}

response = requests.get(url, params=params)
```

<br>

## [IG Hashtag Search](https://developers.facebook.com/docs/instagram-api/guides/hashtag-search) / [IG Hashtag](https://developers.facebook.com/docs/instagram-api/reference/ig-hashtag)

#### Features
- [`Instagram Public Content Access`](https://developers.facebook.com/docs/features-reference/instagram-public-content-access/)

#### Permissions: 
- [`instagram_basic`](https://developers.facebook.com/docs/permissions/reference/instagram_basic)

#### curl:
```
# GET hashtag_id FROM hashtag_string
GET https://graph.facebook.com/v17.0/ig_hashtag_search?user_id=<IG_USER_ID>&q=<HASHTAG>&access_token=<ACCESS_TOKEN>
```
```
GET https://graph.facebook.com/v17.0/<HASHTAG_ID>/recent_media?user_id=<IG_USER_ID>&fields=id,timestamp,caption,media_type,like_count,comments_count&access_token=<ACCESS_TOKEN>&limit=<LIMIT>
```

#### python:
```
# GET hashtag_id FROM hashtag_string
IG_USER_ID = ""
ACCESS_TOKEN = ""
hashtag_name = ""  # hermes

url = "https://graph.facebook.com/v17.0/ig_hashtag_search"

params = {
    "user_id": IG_USER_ID,
    "q": hashtag_name,
    "access_token": ACCESS_TOKEN
}

response = requests.get(url, params=params )
```

```
IG_USER_ID = ""
ACCESS_TOKEN = ""
hashtag_id = ""

url = f"https://graph.facebook.com/v17.0/{hashtag_id}/recent_media"

params = {
    "user_id": IG_USER_ID,
    "fields": "id,timestamp,caption,media_type,like_count,comments_count",
    "access_token": ACCESS_TOKEN,
    "limit": 25
}

response = requests.get(url, params=params)
```

<br>

## other

#### [Handling Errors](https://developers.facebook.com/docs/graph-api/guides/error-handling)
- 실패한 API 요청에서 발생하는 일반적인 오류 응답 
#### [Debug Requests](https://developers.facebook.com/docs/graph-api/guides/debugging)
- 디버그 모드가 활성화된 경우 그래프 API 응답에 요청의 잠재적인 문제를 설명하는 추가 필드를 포함할 수 있습니다.
- 디버그 모드를 활성화하려면 `debug` 쿼리 문자열 매개변수를 사용하세요. 예를 들면 다음과 같습니다.
#### [Paginated Results](https://developers.facebook.com/docs/graph-api/results)
```
{
    "data": [
        ... Endpoint data is here
    ],
    "paging": {
        "cursors": {
            "after": "MTAxNTExOTQ1MjAwNzI5NDE=",
            "before": "NDMyNzQyODI3OTQw"
        },
        "previous": "https://graph.facebook.com/{your-user-id}/albums?limit=25&before=NDMyNzQyODI3OTQw"
        "next": "https://graph.facebook.com/{your-user-id}/albums?limit=25&after=MTAxNTExOTQ1MjAwNzI5NDE="
    }
}
```
- 페이지네이션 된 요청 응답 시 `"paging"`이 존재 함
- `"next"`의 URL을 그대로 요청 하여 탐색 가능
- `"after"`의 내용을 `params["after"]`에 추가하여 기존 url로 요청하여 탐색 가능

- [단, `IG User Business Discovery`의 미디어 페이지 읽기는 `previous`, `next` 필드가 존재하지 않고, `before`, `after` 커서만 존재하므로 수동으로 쿼리 문자열을 구성하여야 함.](https://stackoverflow.com/questions/50387767/instagram-business-discovery-api-pagination-token-not-working)