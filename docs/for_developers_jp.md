# For Developers

開発者向けのmessageを記述する。

# Deployment Strategy

## build

build packageを用いてbuildする。

`Python -m build .`

## upload

test PyPIへのupload.

`twine upload -r testpypi "dist/*"`

PyPIへのupload

`twine upload "dist/*"`

## Testing

testの仕方を記述する。

## deployment process

- `feat/*` branchで開発。
- 単体test合格。
- `feat/*`を`develop`にmerge.
- PyPIへupload.
- `develop`を`master`にmerge.

# Branchs Strategy

branch戦略を記述する。

- `master`

  現在公開中のbranch。

- `develop`

  非破壊的commitのみが許されているbranch。

  masterへmergeする。

- `feat/*`

  破壊的commitができるbranch。

  developへmergeする。

  merge後は削除。


# Directory Strategy

- `.`

  project directoryを表す。このdirectoryで作業する。

- `./docs`

  documentを格納する。

- `./src`
  
  source codeを格納する。

- `./tests`
  
  testを格納する。

- `./Dockefile`
  
  開発環境をDockerで提供する。

- `./requirements.txt`
  
  開発環境に必要なlibraryを記述する。

  `./Dockerfile`から呼び出される。

- `./sandbox.py`
  
  pythonの挙動を確認する用のfile。

