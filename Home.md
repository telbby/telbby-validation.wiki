Welcome to the telbby-validation wiki!

### 배포 방법

```bash
$ yarn build
$ npm publish --access public
```

### 패키지의 특정 버전을 deprecating 하는 방법

```bash
$ npm deprecate @telbby/validation[@<version range>] <message>

# Example
$ npm deprecate @telbby/validation@"<1.1.4" "You must upgrade to version 1.1.4 or higher"
```