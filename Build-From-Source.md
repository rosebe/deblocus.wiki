## Requirements

- git
- golang (1.5 or higher)
- cc
	* Linux: gcc (4.8 or higher)
	* Mac/FreeBSD: cc/clang 
	* Windows: mingw64

## Build

### Linux/FreeBSD/Mac

```shell
$ GOPATH=`pwd` go get github.com/Lafeng/deblocus
```

The executable will be at `./bin/deblocus`

### Linux Trouble

If your glibc version >= 2.14 and want the executable could be compatible with low version glibc host, then use the following command to build.

```shell
$ GOPATH=`pwd` go build -ldflags '-extldflags -Wl,--wrap=memcpy' github.com/Lafeng/deblocus
```

#### Windows

```cmd
> set GOPATH="%cd%"
> go get github.com/Lafeng/deblocus
```

The executable will be at `.\bin\deblocus.exe`
