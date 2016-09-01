[Python Intro](https://github.com/rugbyprof/4103-102-IntroOpSys/blob/master/HelperFiles/Python_Intro.md)

```python
import random

class NumberStuff(object):
	
	def __init__(self):
		self.T = []
	
	"""
	receive a list of floats and convert to int
	"""
	def ftoi(self,L):
		self.reset()
		for x in L:
			self.T.append(int(x))
		return self.T
		
	def itof(self,L):
		self.reset()
		for x in L:
			self.T.append(float(x))
		return self.T
		
	def reset(self):
		self.T = []
		

x = 6
x = int(6.6)
# x = "ba'nana"
# x = 'banan'

L = [3,56,8,9,33,2,4]
LL = []

D = {"hat":5.99,"shoes":99.99,"pants":3.00,"shirt":.50}

T = (3.4,5.6)


for i in range(10,20,3):
	LL.append(i)

L.extend(LL)

#L.insert(3,"pears")

#L.insert(0,D)

print(sorted(L))

a,b = T

print(a)
print(b)

print(L)

for i in range(100):
	L.append(random.uniform(10, 100))
	
print(L)

N = NumberStuff()

L = N.ftoi(L)
print(L)
L = N.itof(L)
print(L)


# for x in L:
# 	if type(x) is dict:
# 		for key,val in D.items():
# 			print(key,val)
# 	elif type(x) is list:
# 		print("list")
# 	else:
# 		print(x)
# print()
```