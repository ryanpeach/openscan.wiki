#Geometric Methods
##Centroid
```python
def centroid(a):
	return np.array(np.round(np.mean(a, axis=0)),dtype=np.int32)
```

##Angle
```python
def angle(origin, c2, c3):
	a1 = np.array(list(origin))
	a2 = np.array(list(c2))
	a3 = np.array(list(origin))
	a4 = np.array(list(c3))
	return np.rad2deg(np.arccos(np.dot((a2-a1),(a4-a3))/(np.linalg.norm(a2-a1)*np.linalg.norm(a4-a3))))
```

##Distance
```python
def dist(a,b):
	"""Simple 2D Distance Formula"""
	return np.sqrt((a[0]-b[0])**2+(a[1]-b[1])**2)
```

##Check Same Length
```python
def allSameLength(poly):
	"""Checks that all lines are the same length"""
        global DTOL
	pairs = [(poly[i-1],poly[i]) for i in range(len(poly))] 	#Get a list of all lines in poly
	lengths = map(lambda (a,b): dist(a,b), pairs)				#Get a list of the length of all pairs in poly
	mean = np.mean(lengths)										#Get the mean of all lengths in poly
	lengths = map(lambda z: np.absolute(z-mean), lengths)		#Get the error from the mean of each length
	return all(iter(map(lambda z: z<DTOL,lengths)))
```

#Data Methods
##Rotate List
```python
def rotateList(l,n):
    return l[n:] + l[:n]
```