
> git@github.com:k33g/Docker-Model-Runner-Langchain-Lab.git

```bash
# Mac users
export CONTENT_PATH=$PWD
docker compose -f oci://dockersamples/labspace-content-dev up -y
```


```bash
# Windows users
$Env:CONTENT_PATH = (Get-Location).Path
docker compose -f oci://dockersamples/labspace-content-dev up -y
```