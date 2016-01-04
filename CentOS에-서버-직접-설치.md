# nginx 설치

[nginx centos 6.x에서 yum 패키지 설치 및 설정](http://blog.freezner.com/archives/556)

# 유저 추가

```
$ adduser rorlab
$ passwd rorlab
$ visudo
```

`visudo` 실행후 오픈된 창에서 root 를 찾아서 동일하게 복사후 root를 rorlab으로 변경. rorlab 유저가 sudo 명령어 사용할 수 있게 된다.
비밀번호 없이 sudo 하게 하려면 `rorlab  ALL = (ALL) NOPASSWD: ALL` 이런식으로 수정

- [How To Add and Delete Users on Ubuntu 12.04 and CentOS 6](https://www.digitalocean.com/community/tutorials/how-to-add-and-delete-users-on-ubuntu-12-04-and-centos-6)

# ruby 버전 설치

```
$ git clone https://github.com/rbenv/rbenv.git ~/.rbenv
$ cd ~/.rbenv && src/configure && make -C src
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
$ echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
$ git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
$ rbenv install 2.3.0
$ rbenv global 2.3.0
```

