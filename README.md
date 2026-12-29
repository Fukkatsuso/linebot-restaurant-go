# Restaurant Search App By Golang
[![Deploy](https://github.com/Fukkatsuso/linebot-restaurant-go/workflows/Deploy/badge.svg)](https://github.com/Fukkatsuso/linebot-restaurant-go/actions?query=workflow%3ADeploy)

## Setup
### Env
```sh
cat <<EOS >> ./go-app/secret.env
LINE_CHANNEL_ID=hoge
LINE_CHANNEL_SECRET=fuga
LINE_CHANNEL_TOKEN=hogefuga
GCP_PLACES_API_KEY=AAAAA
DATASTORE_PROJECT_ID=restaurant-search-XXXXXX
EOS

cat <<EOS >> ./datastore/secret.env
DATASTORE_PROJECT_ID=restaurant-search-XXXXXX
EOS
```


## Run and Debug
```sh
docker-compose up
(another tab) ngrok http 8080
```

## Deploy to Cloud Run
### Cloud Shell上での準備
1. プロジェクトの作成
```sh
export PROJECT_ID=restaurant-search-XXXXXX
export REGION=asia-northeast1
gcloud projects create --name ${PROJECT_ID}
gcloud config set project ${PROJECT_ID}
gcloud config set run/region ${REGION}
```

2. APIを有効化(課金も有効にする)
```sh
gcloud services enable run.googleapis.com

gcloud alpha billing accounts list
gcloud alpha billing projects link ${PROJECT_ID} --billing-account YYYYYY-ZZZZZZ-AAAAAA
gcloud services enable cloudbilling.googleapis.com
gcloud services enable cloudbuild.googleapis.com
```

3. サービスアカウントの作成
```sh
export SA_NAME=githubactions
gcloud iam service-accounts create ${SA_NAME} \
  --description="used by GitHub Actions" \
  --display-name="${SA_NAME}"
gcloud iam service-accounts list

export IAM_ACCOUNT=${SA_NAME}@${PROJECT_ID}.iam.gserviceaccount.com
```

4. role付与 - [参考](https://cloud.google.com/run/docs/reference/iam/roles?hl=ja#additional-configuration)
```sh
gcloud projects add-iam-policy-binding ${PROJECT_ID} --member="serviceAccount:${IAM_ACCOUNT}" \
  --role="roles/run.admin"
gcloud projects add-iam-policy-binding ${PROJECT_ID} --member="serviceAccount:${IAM_ACCOUNT}" \
  --role="roles/artifactregistry.writer"

export PROJECT_NUMBER=$(gcloud projects describe ${PROJECT_ID} --format="value(projectNumber)")
gcloud iam service-accounts add-iam-policy-binding ${PROJECT_NUMBER}-compute@developer.gserviceaccount.com --member="serviceAccount:${IAM_ACCOUNT}" \
  --role="roles/iam.serviceAccountUser"
```

5. Workload Identity Federation の設定 - [参考](https://github.com/google-github-actions/auth#workload-identity-federation-through-a-service-account)

サービスアカウントキーは使わず、GitHub Actions の OIDC トークンで認証する。
このリポジトリの master ブランチで動くワークフローだけを許可する(IDは改名や再取得の影響を受けない数値ID)。
```sh
gcloud services enable iam.googleapis.com iamcredentials.googleapis.com sts.googleapis.com --project=${PROJECT_ID}

# gh api repos/Fukkatsuso/linebot-restaurant-go -q .id
export REPO_ID=244607746

gcloud iam workload-identity-pools create github \
  --project=${PROJECT_ID} \
  --location=global \
  --display-name="GitHub Actions"

gcloud iam workload-identity-pools providers create-oidc linebot-restaurant-go \
  --project=${PROJECT_ID} \
  --location=global \
  --workload-identity-pool=github \
  --display-name="linebot-restaurant-go" \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository_id=assertion.repository_id,attribute.ref=assertion.ref" \
  --attribute-condition="assertion.repository_id == '${REPO_ID}' && assertion.ref == 'refs/heads/master'"

gcloud iam service-accounts add-iam-policy-binding ${IAM_ACCOUNT} \
  --project=${PROJECT_ID} \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/github/attribute.repository_id/${REPO_ID}"

# GitHub Secret に登録する値
echo "GCP_WORKLOAD_IDENTITY_PROVIDER: projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/github/providers/linebot-restaurant-go"
echo "GCP_SERVICE_ACCOUNT: ${IAM_ACCOUNT}"
```

### GitHub Secret
- LINE_CHANNEL_ID
- LINE_CHANNEL_SECRET
- LINE_CHANNEL_TOKEN
- GCP_PLACES_API_KEY
- GCP_PROJECT: プロジェクトID
- GCP_REGION: Cloud Runのリージョン
- GCP_WORKLOAD_IDENTITY_PROVIDER: Workload Identity Provider のリソース名(手順5の出力)
- GCP_SERVICE_ACCOUNT: デプロイ用サービスアカウントのメールアドレス(手順5の出力)

### GitHubへPush
- masterブランチへ
- Google App Engineを有効化していないとDatastoreが使用できないので注意
