# BinaryMappingCodeTest  
新調したPCでのGitおよびSourceTreeの再構築を兼ねたリポジトリのアップロードテスト  

# ファイルの内容  
バイナリデータを独自の構造体に落とし込み、専用の読み込みプログラムを使うことで「構造体の可視化」と「I/O処理の簡素化」を行い、実際に出力されるバイナリデータのひな型として機能する。  
  
---  
  
# \[NAME : Name\]  
\[NAME : Name\]はBinaryMappingの名前を決める要素を表す  
  
---  
  
# \[Include : { FilePath }\]  
\[Include : { FilePath }\]は外部の*.azbinファイルを参照する際に必要となる  
  
---  
  
# ルート要素 \[MAP_ROOT : NAME\]  
ルート要素を表すMAP_ROOTでは、\[Chunk : Name\]の集まりのうちいずれか1つを指定することでそのChunkをルート要素として指定する。  
  
---  
  
# \[Identifier : Name\]  
\[Identifier : Name\]では、Chunk内の要素を表す際に名前を使用するかインデックスを使用するかを指定する。  
  
\[Name\]の場合
  
```
[Chunk : TestData1]
{
    "0" | INT_32 // or [INT : SIZE<4>]
    "1" | INT_32
    "2" | INT_16
    "3" | BYTEARRAY <5, 7> //BYTEARRAY, 5 (or ComponentName) => DataLength, 7 => Count | 1, 2, 1, 1
    "4" | REF <TestData2> //or [REF : 1]
    "5" | FLOAT <SINGLE>
    "6" | BOOLEAN <1>
    "7" | ENUM <TestEnumValue, INT> //INT or BYTE, BOOLEAN only
    "8" | BYTEARRAY <TestData18, 3>
}
```
  
\[Index\]の場合
  
```
[Chunk : TestData1]
{
    0 | INT_32 // or [INT : SIZE<4>]
    1 | INT_32
    2 | INT_16
    3 | BYTEARRAY <5, 7> //BYTEARRAY, 5 (or ComponentName) => DataLength, 7 => Count | 1, 2, 1, 1
    4 | REF <TestData2> //or [REF : 1]
    5 | FLOAT <SINGLE>
    6 | BOOLEAN <1>
    7 | ENUM <TestEnumValue, INT> //INT or BYTE, BOOLEAN only
    8 | BYTEARRAY <TestData18, 3>
}
```
  
\[None\]の場合
  
```
[Chunk : TestData1]
{
    INT_32 // or [INT : SIZE<4>]
    INT_32
    INT_16
    BYTEARRAY <5, 7> //BYTEARRAY, 5 (or ComponentName) => DataLength, 7 => Count | 1, 2, 1, 1
    REF <TestData2> //or [REF : 1]
    FLOAT <SINGLE>
    BOOLEAN <1>
    ENUM <TestEnumValue, INT> //INT or BYTE, BOOLEAN only
    BYTEARRAY <TestData18, 3>
}
```
  
---
  
# \[STBIN : \<Value\>\]  
\[STBIN : \<Value\>\]はプログラムの始まりと終了を表し、\[STBIN : 1\]は開始、\[STBIN : 0\]は終了を表す。  
\<Value\>に入る値は0または1のみとなる。  
  
---  
  
\[Chunk : Name\]は一つのデータのまとまりを表し、具体的な例としては次のようになる。  

例えば次のようなバイナリデータ  
  
\[Binary\]  
10 00 00 00 30 00 80 00 00 00 01 00 00 00 16 00 00 00  
  
がある場合、BinaryMappingにおける記述は次のようになる。  
  
```
[Chunk : Test]  
{
    INT_32
    INT_16
    BYTEARRAY <4, 3>
}
```
  
この構造体をバイナリデータで示すと次のようになる。  
  
\[10 00 00 00\] \[30 00\] \[80 00 00 00 01 00 00 00 16 00 00 00\]  
  
---  
  
# ループ  
  
ループを表すコードはBinaryMappingでは次のようになる。IS_INDEXに入る数字はループの回数を表す

```
[LOOP => IS_INDEX <5>]
{
    "0" | BYTE_3
    "1" | FLOAT <DOUBLE>
    "2" | FLOAT <SINGLE>
}
```
  
上記のコードではIS_INDEXに入るループの数は固定されているが、次のように直接式を入力することも可能となっている  
  
```
[LOOP => IS_INDEX <((4 + 8) + (6 - 3)) / 3>]
{
    "0" | BYTE_3
    "1" | FLOAT <DOUBLE>
    "2" | FLOAT <SINGLE>
}
```
---  
  
# 配列  
配列を表すコードはBinaryMappingではARRAYで表現され、特定のTYPEでは第二引数以降で個別の設定ができる (現状こちらに関しては未完成の処理もあるため、完成次第追記する)。  

  

```
"BYTE_ARRAY" | ARRAY <TYPE=BYTE, LENGTH=3, SIZE=4> //SIZE=バイト数
 "ENUM_VALUE_ARRAY" | ARRAY <TYPE=ENUM, LENGTH=3, TARGET=TestEnumValue2> //TARGET -> [ENUM] キーワードから始まる列挙型
"STRING_ARRAY" | ARRAY <TYPE=STRING, LENGTH=3> //LENGTH -> 文字列の長さ (固定)
```
