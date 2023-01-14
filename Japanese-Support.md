Lute users who are studying Japanese will need to install MeCab and an appropriate dictionary for parsing Japanese text.  If MeCab is not installed or not on your PATH, you will not be able to parse Japanese texts.

## For Mac

You can install MeCab and a dictionary using `homebrew`:

```
brew install mecab
brew install mecab-ipadic
```

Then test it:

```
$ mecab
すもももももももものうち
すもも    名詞,一般,*,*,*,*,すもも,スモモ,スモモ
も    助詞,係助詞,*,*,*,*,も,モ,モ
もも    名詞,一般,*,*,*,*,もも,モモ,モモ
```

etc.

## For Windows

> TODO: better instructions

On Windows, Lute tests a few places for MeCab:

```
where /R "%ProgramFiles%\\MeCab\\bin" mecab.exe'
where /R "%ProgramFiles(x86)%\\MeCab\\bin" mecab.exe'
where mecab.exe
```

## For Linux

Use apt-get:

```
sudo apt-get update -y
sudo apt-get install -y mecab mecab-ipadic-utf8
```

Then test it:

```
$ mecab
すもももももももものうち
すもも    名詞,一般,*,*,*,*,すもも,スモモ,スモモ
も    助詞,係助詞,*,*,*,*,も,モ,モ
もも    名詞,一般,*,*,*,*,もも,モモ,モモ
```

etc.
