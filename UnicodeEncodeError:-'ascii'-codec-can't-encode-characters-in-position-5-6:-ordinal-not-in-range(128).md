# UnicodeEncodeError: 'ascii' codec can't encode characters in position 5-6: ordinal not in range(128)

```
Traceback (most recent call last):
  File "/root/youdao/main.py", line 242, in <module>
    main()
  File "/root/youdao/main.py", line 239, in main
    query(keyword, use_db, use_api, play_voice, use_dict)
  File "/root/youdao/main.py", line 119, in query
    show_result(result)
  File "/root/youdao/main.py", line 36, in show_result
    print colored(u'美音:', 'blue'), colored('[%s]' % result['basic']['us-phonetic'], 'green'),
UnicodeEncodeError: 'ascii' codec can't encode characters in position 5-6: ordinal not in range(128)
```

# 解决方案

locale 查看系统编码相关的环境变量

locale -a 查看系统支持的编码

尝试修改系统编码为UTF-8相关。如docker/ubuntu的启动指令中添加

```
--env LC_ALL=C.UTF-8
```