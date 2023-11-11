---

**This documentation is deprecated/obsolete.**
Lute v2 has been replaced by Lute v3, a full Python rewrite.  Please see the [Lute v3 manual](https://jzohrab.github.io/lute-manual/intro.html) which includes notes on installation.  If you have Lute v2, you can easily [migrate to v3](https://jzohrab.github.io/lute-manual/v2-to-v3.html). _Thank you!_

---


Lute users who are studying Japanese will need to install MeCab and an appropriate dictionary for parsing Japanese text.  If MeCab is not installed or not on your PATH, you will not be able to parse Japanese texts.

## Mac

You can install MeCab and a dictionary using `homebrew`:

```
brew install mecab
brew install mecab-ipadic
```

## Windows

> better instructions needed!  Let me know if you have any hints.

On Windows, Lute tests a few places for MeCab:

```
where /R "%ProgramFiles%\\MeCab\\bin" mecab.exe'
where /R "%ProgramFiles(x86)%\\MeCab\\bin" mecab.exe'
where mecab.exe
```

## Linux

Use apt-get:

```
sudo apt-get update -y
sudo apt-get install -y mecab mecab-ipadic-utf8
```

## Testing your MeCab installation

Test mecab from the terminal:

```
$ mecab
すもももももももものうち
すもも    名詞,一般,*,*,*,*,すもも,スモモ,スモモ
も    助詞,係助詞,*,*,*,*,も,モ,モ
もも    名詞,一般,*,*,*,*,もも,モモ,モモ
```

Windows users may need to type the full path.