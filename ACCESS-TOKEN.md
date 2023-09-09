API요청 시 필요 한 액세스 토큰

## [액세스 레벨](https://developers.facebook.com/docs/graph-api/overview/access-levels/#standard-access)

액세스 레벨은 비즈니스, 소비자 및 게이밍 앱의 권한과 기능에 적용되는 그래프 API 권한 부여의 추가적인 레이어입니다.

- `Standard Access` : 앱에서 역할이 부여된 앱 사용자에게만 활성화되는 권한
- `Advanced Access` : 모든 앱 사용자에게 활성화되는 권한 (앱 역할이 부여되지 않은 사용자)

→ 앱 권한이 있는 계정으로만 개발할 예정이기에 고려대상 X


## [ACCESS TOKEN](https://developers.facebook.com/docs/facebook-login/guides/access-tokens)

### [만료기한 체크](https://developers.facebook.com/docs/facebook-login/guides/%20access-tokens/debugging) (DEBUG_TOKEN)

#### debug_token 요청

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

    response = requests.get(end_point, params=params)
    expires_at = response.json()["data"]["expires_at"]

    return datetime.datetime.fromtimestamp(expires_at)
```

#### debug_token 응답 예

```
{ "data":{ "app_id":"{app-id}", "type":"USER", "application":"{app-name}", "data_access_expires_at":1576687825, "expires_at":1570820400, "is_valid":true, "scopes":[ "pages_show_list", "public_profile" ], "granular_scopes":[ { "scope":"pages_show_list", "target_ids":[ "{page-1-app-can-access-id}", "{page-2-app-can-access-id}" ] } ], "user_id":"10215241773831025" } }
```

### [장기토큰으로 전환](https://developers.facebook.com/docs/facebook-login/guides/access-tokens/get-long-lived) (FB개발자 웹에서도 가능)
```
def token_exchange(CLIENT_ID, CLIENT_SECRET, access_token):
    """
    장기토큰으로 전환.
    앱 설정에서 클라이언트 ID, SECRET 확인 가능.
    client == app
    """
    end_point = f"https://graph.facebook.com/v17.0/oauth/access_token"
    params = {
        "grant_type": "fb_exchange_token",
        "client_id": CLIENT_ID,
        "client_secret": CLIENT_SECRET,
        "fb_exchange_token": access_token
    }
    response = requests.get(end_point, params=params)
    token = response.json()["access_token"]
    print(token)
    return token
```

### [access token 에서 ig user id 얻는 방법](https://developers.facebook.com/docs/instagram-api/getting-started)
- step : `access token` → `facebook page id` → `instagram user id`
- facebook user id는 필요 없음

#### GET fb_page_id FROM access_token

```
access_token = ""

url = "https://graph.facebook.com/v17.0/me/accounts"
params={"access_token": access_token}

response = requests.get(url, params=params)
fb_page_id = response.json()["data"][0]["id"]
```

#### GET ig_user_id FROM access_token, fb_page_id

```
access_token = ""
fb_page_id = ""

url = f"https://graph.facebook.com/v17.0/{fb_page_id}"
params = {"fields": "instagram_business_account", "access_token": access_token}

response = requests.get(url, params=params)
ig_user_id = response.json()["instagram_business_account"]["id"]
```

#### 외 fb_user_id 얻는 법

```
access_token = ""

url = f"https://graph.facebook.com/v17.0/me"
params = {"access_token": access_token}

response = requests.get(url, params=params)
fb_user_id = response.json()["id"]
```

<br>