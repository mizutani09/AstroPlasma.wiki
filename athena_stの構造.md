# athena_stの構造

## ブランチの種類
今後新たにブランチを作るときは、特段の事情がない限りathena-masterからブランチを作る。以下は全て、絶対に変更を加えない（push しない）よう注意する。
  - athena-master: athena++のmasterに完全に追随するブランチ。新機能を追加するときは、基本的にはまずここからブランチを切るようにする。  
  - master: athena_st の master ブランチ。astro plasmaグループのメンバーに配布するのに適した、ある程度一般性のあるコード。（ただし、まだ upstream/masterと内容は同じ）。  
  - dual_en_ver2: dual energy formalism を追加し、公開用に準備しているブランチ。ほぼテストは終わったので実用できます。  
  - dual_en_boris: dual energy formalism + Boris correction を実装したもの。dual_en_ver2 からブランチを切っている。  
  - stardisk: 高棹さんの研究のメインブランチ。master よりは特殊性が強い。dual_en_boris からブランチを切っている。  

ブランチの切り方やその後のcommit, pushなどの操作は[こちら](https://www.dropbox.com/scl/fi/l84kwmc7akmh4yfi4dqqs/git_manual.pdf?rlkey=2e7svdjiuzvzhi4okv7pz4u4b&e=1&dl=0)を参照。