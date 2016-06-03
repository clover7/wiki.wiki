http://jeonmyung.tistory.com/entry/AngulrsJS-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-01-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%B0%8F-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1


1. install npm
 $ node --version

2. install grunt
WebPreviewer heaun.b$ sudo npm install -g grunt -cli
Password:
/usr/local/bin/grunt -> /usr/local/lib/node_modules/grunt/bin/grunt

http://gruntjs.com/getting-started

uhealthui-MacBook-Pro-2:WebPreviewer heaun.b$ grunt webserver
grunt-cli: The grunt command line interface (v1.2.0)

Fatal error: Unable to find local grunt.

If you're seeing this message, grunt hasn't been installed locally to
your project. For more information about installing and configuring grunt,
please see the Getting Started guide:

http://gruntjs.com/getting-started
uhealthui-MacBook-Pro-2:WebPreviewer heaun.b$ whereis grunt
uhealthui-MacBook-Pro-2:WebPreviewer heaun.b$ npm install grunt
npm WARN prefer global coffee-script@1.10.0 should be installed with -g
angular-seed@0.0.0 /Users/heaun.b/Documents/Source/WebPreviewer
+-- grunt@1.0.1  extraneous
+-- karma@0.13.22
| +-- chokidar@1.5.1
| | `-- fsevents@1.0.12
| |   `-- node-pre-gyp@0.6.25
| |     +-- nopt@3.0.6 
| |     | `-- abbrev@1.0.7 
| |     `-- request@2.69.0
| |       `-- form-data@1.0.0-rc4
| |         `-- async@1.5.2 
| `-- colors@1.1.2 
`-- protractor@3.3.0
  `-- request@2.67.0
    `-- form-data@1.0.0-rc4
      `-- async@1.5.2 

 
* grunt 
자바스크립트 프로젝트를 위한 태스크 기반의 라인 빌드 툴

3. npm install
package.json 에 명시된 다른 모듈들을 내려받아 로컬에 위치시켜준다.   


4. grunt webserver

5. bower
uhealthui-MacBook-Pro-2:WebPreviewer heaun.b$ bower

Usage:

    bower <command> [<args>] [<options>]
Commands:

    cache                   Manage bower cache
    help                    Display help information about Bower
    home                    Opens a package homepage into your favorite browser
    info                    Info of a particular package
    init                    Interactively create a bower.json file
    install                 Install a package locally
    link                    Symlink a package folder
    list                    List local packages - and possible updates
    login                   Authenticate with GitHub and store credentials
    lookup                  Look up a package URL by name
    prune                   Removes local extraneous packages
    register                Register a package
    search                  Search for a package by name
    update                  Update a local package
    uninstall               Remove a local package
    unregister              Remove a package from the registry
    version                 Bump a package version
Options:

    -f, --force             Makes various commands more forceful
    -j, --json              Output consumable JSON
    -l, --loglevel          What level of logs to report
    -o, --offline           Do not hit the network
    -q, --quiet             Only output important information
    -s, --silent            Do not output anything, besides errors
    -V, --verbose           Makes output more verbose
    --allow-root            Allows running commands as root
    -v, --version           Output Bower version
    --no-color              Disable colors
See 'bower help <command>' for more information on a specific command.

uhealthui-MacBook-Pro-2:WebPreviewer heaun.b$ 


6. bower install angular.js

uhealthui-MacBook-Pro-2:WebPreviewer heaun.b$ bower install angular
bower angular#*                 cached https://github.com/angular/bower-angular.git#1.5.6
bower angular#*               validate 1.5.6 against https://github.com/angular/bower-angular.git#*
bower angular#1.5.6             cached https://github.com/angular/bower-angular.git#1.5.6
bower angular#1.5.6           validate 1.5.6 against https://github.com/angular/bower-angular.git#1.5.6
uhealthui-MacBook-Pro-2:WebPreviewer heaun.b$ 

uhealthui-MacBook-Pro-2:WebPreviewer heaun.b$ bower init
bower existing      The existing bower.json file will be used and filled in
? name HtmlPreviewer
? description android webview html source convert to html source 
? main file index.html                                                                                     
? what types of modules does this package expose? 
? keywords HtmlPreviewer
? authors clover
? license MIT
? homepage https://github.com/angular/angular-seed
? set currently installed components as dependencies? Yes
? add commonly ignored files to ignore list? Yes
? would you like to mark this package as private which prevents it from being accidentally published to the registry? Yes

{
  name: 'HtmlPreviewer',
  description: 'android webview html source convert to html source',
  version: '0.0.0',
  homepage: 'https://github.com/angular/angular-seed',
  license: 'MIT',
  private: true,
  dependencies: {
    angular: '~1.5.0',
    'angular-route': '~1.5.0',
    'angular-loader': '~1.5.0',
    'angular-mocks': '~1.5.0',
    'html5-boilerplate': '^5.3.0'
  },
  authors: [
    'clover'
  ],
  main: 'index.html',
  moduleType: [],
  keywords: [
    'HtmlPreviewer'
  ],
  ignore: [
    '**/.*',
    'node_modules',
    'bower_components',
    'app/bower_components',
    'test',
    'tests'
  ]
}

? Looks good? Yes

bower.json 이 생성된다. 