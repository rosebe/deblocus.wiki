## Configuration

**1)**  Kcp Mod Params: 
   ### normal、fast、turbo

``` 
switch t.kcpMode {
  case "normal":
     t.kcpParams = []int{0, 40, 2, 1}
  case "fast":
    t.kcpParams = []int{0, 20, 2, 1}
  case "turbo":
    t.kcpParams = []int{0, 10, 2, 1}
  default:
    goto err
}
		
```
# 
