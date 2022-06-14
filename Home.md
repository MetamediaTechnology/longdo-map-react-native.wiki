# Longdo Map React Native API Reference

## `Longdo` Static object
### Props
- apiKey: string 

### Methods
```
static(type: string, name: string): Object
```
Get map's static object  
[Avaliable types and their names](https://api.longdo.com/map3/doc-native.html#static)
```
object(type: string, ...args): Object
```
Create map's object  
[Avaliable types and their arguments](https://api.longdo.com/map3/doc-native.html#object)
```
isSameObject(a: Object, b: Object): boolean
```
Indicates whether two objects are the same
***
## `Longdo.MapView` Component
### Props
[Avaliable props](https://api.longdo.com/map3/doc-native.html#MapView)
### Methods
```
call(method: string, ...args): Promise
```
Call map's methods  
[Avaliable methods and their arguments](https://api.longdo.com/map3/doc-native.html#call)
```
objectCall(object: Object, method: string, ...args): Promise
```
Call map object's methods  
[Avaliable object's methods and their arguments](https://api.longdo.com/map3/doc-native.html#objectCall)