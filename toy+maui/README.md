```bash
#수정필요
go env -w CGO_ENABLED=1
go env -w CC=$PWD/../android-ndk-r28c/toolchains/llvm/prebuilt/linux-x86_64/bin/armv7a-linux-androideabi21-clang
GOOS=android GOARCH=arm GOARM=7 go build portal-toys/rolling-paper -o build/rolling-paper.so -buildmode=c-shared
```