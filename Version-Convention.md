# App version convention

## Update log
### 2015/11/03 0022
1.  Server versioning guide added

## `A.B.C.D`
### For Android + iOS + Server

- A: API version number
	- This number will increase iff the API version it is calling changes
- B: Big updates
	- Huge UI revemp
	- New major features
	- etc
- C: small updates
	- Bug fixes
	- Minor features added
	- etc
- D: emergency bug fixes
	- Something was wrong with the `A.B.C.?` and it needs to get update immediately
	- It will stays `0` for most of the build

# API version convention
## `vX`
###When will `X`++?
- When incompetibilities occur
	- Database schema changed
	- Replacing a API with another
	- etc