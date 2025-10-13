# How to use
Create translation file in `./` or the `config open` dir

file.stem: lang_`lang_tag`  
file.suffix: `.json` or `.toml`  
e.g. `lang_zh_Hant_HK.toml`

Necessary keys:  
`LANG_TAG`: lang tag str  
`LANG_MAP`: dict[str, str]


# Eexample

## TOML
`lang_en_GB.toml`
```toml
LANG_TAG = "en-GB"

[LANG_MAP]
# Enum Extra_text_index
HELP_DOC = "English - US - help ..."
NEW_VER_TIP = "{} has new version {}. You can download it: {}"
# str: str
"I left my ​​trunk​​ in the ​​elevator​​ of my ​​apartment​​ ​​building​​. I need to go ​​check​​ if it's still there." = "I left my ​​boot​​ in the ​​lift​​ of my ​​flat​​ ​​block​​. I need to go ​​check​​ if it's still there." # US -> GB
```

## JSON
`lang_zh_Hant_TW.json`
```json
{
  "LANG_TAG": "zh-Hant-TW",
  "LANG_MAP": {
    "HELP_DOC": "台標繁體幫助文件 ...",
    "org lang": "原語言"
  }
}
```