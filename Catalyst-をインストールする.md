####環境

- CentOS 6.5  
- Apache HTTP Server 2.2.15  
- mod_perl-2.0.4-11  

####Apache HTTP Server をインストール

    # yum install httpd





####mod_perl が無いとき

mod_perl(.so) とは Apache HTTP Server の上で Perl コードを実行できるようにする「共有ライブラリ」です。

(確認)

    # ls /etc/httpd/modules/

インストール

    # yum install mod_perl




####cpan をインストール

    # yum install cpan






####gcc をインストール

Catalyst のインストールには一部 XS(C言語で記述した処理を Perl のライブラリとして作成するための仕組み) を利用するシーンがあるため、gcc は入れておかないとインストールはできません。

    # yum install gcc

当然ながら make も必要

    # yum install make








####Catalyst をインストールする前に

Catalyst のインストール作業は非常に長く(10分以上付きっきりになる)何度も [enter] を押すことになるので、これを回避するには cpan の設定を変更します。  
  
cpan を起動

    # cpan

cpan の環境変数 prerequisites_policy を follow に変更します。これは、「インストーラーに従って必須モジュールを自動的にインストールする」ということを意味します。cpan のコンソールで作業します。

    cpan[*]> o conf prerequisites_policy follow
    cpan[*]> o conf commit

このまま運用しても差し支えありませんが、気持ち悪いと思う人はデフォルト(ask)に戻しておくとよいでしょう。

    cpan[*]> o conf prerequisites_policy ask
    cpan[*]> o conf commit

ついでに build_requires_install_policy も yes に変更。

```
cpan[*]> o conf build_requires_install_policy yes
cpan[*]> o conf commit
```







####Catalyst をインストール


    # cpan Catalyst
    # cpan Catalyst::Devel
    # cpan Catalyst::Engine::Apache






####Catalystで使用するテンプレートエンジンをインストール

    # cpan Catalyst::View::TT



