# 格式化输出
`print("I'm %s. I'm %d year old" % ('Vamei', 99))`  
`print("I'm %(name)s. I'm %(age)d year old" % {'name':'Vamei', 'age':99})`
# log
```python
import logging
logger = logging.getLoger(__name__)
logger.info("for your log")
```