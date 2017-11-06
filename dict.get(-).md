Python 字典(Dictionary) `get()` 函数返回指定键的值，如果值不在字典中返回默认值None。

      #!/usr/bin/python

      dict = {'Name': 'Zara', 'Age': 27}

      print "Value : %s" %  dict.get('Age')
      print "Value : %s" %  dict.get('Sex')

以上实例输出结果为：

      Value : 27
      Value : None