# 以下改造项适用于子工程

# 配置

> 以`fms-base-front`为例

- 新增如下依赖

```
yarn add @dzg/babel-plugin-add-scope -D
yarn add @dzg/entry-webpack-plugin -D
yarn add @dzg/postcss-plugin-add-scope -D
```

- 添加如下命令

`build:micro`、`dev:micro`

```js
//package.json
...
"scripts": {
    "test": "mocha --compilers js:@babel/register --require ./test/setup.js",
    "build": "node build/build.js",
+   "build:micro": "node build/build.micro.js",
    "ie8": "node build/server.js --ie8",
    "dev": "node build/server.js",
+   "dev:micro": "node build/server.micro.js",
    "javaer-dev": "node build/server.js --javaer",
    "uglify": "uglifyjs  "
  },
...
```

- 新建文件 `build/server.micro.js`

```js
const webpack = require("webpack");
const WebpackDevServer = require("webpack-dev-server");
const opn = require("opn");
const path = require("path");
const config = require("../config");
function resolve(dir) {
  return path.join(__dirname, "..", dir);
}
// const clearConsole = require('react-dev-utils/clearConsole');
const formatWebpackMessages = require("react-dev-utils/formatWebpackMessages");

const chalk = require("chalk");
const historyApiFallback = require("connect-history-api-fallback");
const webpackConfig = require("./webpack.dev.micro.conf");

let compiler;

// const isInteractive = process.stdout.isTTY;

// const hotUpdate = process.argv.indexOf('--ie8') === -1

function setupCompiler(host, port, protocol) {
  const entry = webpackConfig.entry;
  Object.keys(entry).forEach(function(key) {
    entry[key].unshift("react-dev-utils/webpackHotDevClient");
  });

  compiler = webpack(webpackConfig);

  compiler.plugin("invalid", function() {
    console.log("Compiling...");
  });

  let isFirstCompile = true;
  compiler.plugin("done", function(stats) {
    const messages = formatWebpackMessages(stats.toJson({}, true));
    const isSuccessful = !messages.errors.length && !messages.warnings.length;
    const showInstructions = isSuccessful && isFirstCompile;

    if (isSuccessful) {
      console.log(chalk.green("Compiled successfully!"));
    }

    if (showInstructions) {
      const add = protocol + "://" + host + ":" + port + "/";
      console.log();
      console.log("The app is running at:");
      console.log();
      console.log("  " + chalk.cyan(add));
      console.log();
      console.log("Note that the development build is not optimized.");
      opn(add);
      //  console.log(`To create a production build, use ${chalk.cyan('npm run build')}.`);
      console.log();
      isFirstCompile = false;
    }

    // If errors exist, only show errors.
    if (messages.errors.length) {
      console.log(chalk.red("Failed to compile."));
      console.log();
      messages.errors.forEach(message => {
        console.log(message);
        console.log();
      });
      return;
    }

    // Show warnings if no errors were found.
    if (messages.warnings.length) {
      console.log(chalk.yellow("Compiled with warnings."));
      console.log();
      messages.warnings.forEach(message => {
        console.log(message);
        console.log();
      });
      // Teach some ESLint tricks.
      console.log("You may use special comments to disable some warnings.");
      console.log(
        "Use " +
          chalk.yellow("// eslint-disable-next-line") +
          " to ignore the next line."
      );
      console.log(
        "Use " +
          chalk.yellow("/* eslint-disable */") +
          " to ignore all warnings in a file."
      );
    }
  });
}

function runDevServer(host, port, protocol) {
  const server = new WebpackDevServer(compiler, {
    compress: true,
    clientLogLevel: "none",
    contentBase: "./dist", //本地服务器所加载的页面所在的目录
    publicPath: "/",
    hot: true,
    quiet: true,
    disableHostCheck: true,
    watchOptions: {
      // ignored: /node_modules/,
    },
    proxy: config.dev.proxyTable,
    // 允许跨域获取资源
    headers: {
      "Access-Control-Allow-Origin": "*"
    }
  });

  server.use(
    historyApiFallback({
      disableDotRule: true,
      htmlAcceptHeaders: ["text/html", "*/*"]
    })
  );

  server.listen(port, function(err) {
    if (err) {
      return console.log(err);
    }

    console.log(chalk.cyan("Starting the development server..."));
    console.log();
  });
}

function run(port) {
  const protocol = process.env.HTTPS === "true" ? "https" : "http";
  const host = require("quick-local-ip").getLocalIP4();
  // const host = "sdf.600jit.com";
  setupCompiler(host, port, protocol);
  runDevServer(host, port, protocol);
}

run(config.dev.port);
```

- 新建文件 `build/webpack.dev.micro.conf.js`

```js
const config = require("../config");
const devWebpackConfig = require("./webpack.dev.conf");
const utils = require("./utils");

module.exports = {
  ...devWebpackConfig,
  entry: {
    index: [utils.resolve("src/index.jsx")]
  },
  output: {
    path: config.build.assetsRoot,
    filename: "[name].js",
    library: "fms-base-front",
    libraryTarget: "umd",
    publicPath: `http://sdf.600jit.com:${config.dev.port}/`
  }
};
```

- 修改文件 `build/webpack.dev.conf.js`

```js
// ...
+ const EntryWebpackPlugin = require('@dzg/entry-webpack-plugin');

module.exports = merge(baseWebpackConfig, {
  mode: 'development',
  // ...
  plugins: [
    new webpack.DefinePlugin({
      'process.env': config.dev.env,
    }),
    // https://github.com/glenjamin/webpack-hot-middleware#installation--usage
    new webpack.HotModuleReplacementPlugin(),
    // new webpack.NoEmitOnErrorsPlugin(),
    // https://github.com/ampedandwired/html-webpack-plugin
    new HtmlWebpackPlugin({
      filename: 'index.html',
      template: config.dev.htmlTemplate,
      title: config.common.htmlTile,
      _timeStamp: new Date().getTime(),
-     inject: false,
+     inject: false,
-     fmsFrontContext: javaer ? '/fms-front' : '',
-     fmsfinanceFrontContext: '/fmsfinance-front',
-     fmsCrmFrontContext: javaer ?'/fms-crm-front' : '',
    }),
    new FriendlyErrorsPlugin(),
    new MiniCssExtractPlugin({
      filename: 'css/[name].css',
    }),
+   new EntryWebpackPlugin({
+     entryName: 'index',
+     moduleName: 'fms-base-front',
+   }),
  ],
});

```

- 新建文件 `build/build.micro.js`

```js
require("./check-versions")();

process.env.NODE_ENV = "production";

const ora = require("ora");
const rm = require("rimraf");
const path = require("path");
const chalk = require("chalk");
const webpack = require("webpack");
const config = require("../config");
const webpackConfig = require("./webpack.prod.micro.conf");
// const compressJs = require('./compress-js')

const spinner = ora("building for production...");
spinner.start();

rm(path.join(config.build.assetsRoot, config.build.assetsSubDirectory), err => {
  if (err) throw err;
  webpack(webpackConfig, function(err, stats) {
    spinner.stop();
    if (err) throw err;
    process.stdout.write(
      stats.toString({
        colors: true,
        modules: false,
        children: false,
        chunks: false,
        chunkModules: false
      }) + "\n\n"
    );
    // console.log(chalk.cyan('  编译完成，开始压缩JS ...\n'))

    // compressJs(path.resolve(__dirname,'../dist/static/js'))

    // console.log(chalk.cyan('  JS压缩完成 ...\n'))
    console.log(
      chalk.yellow(
        "  Tip: built files are meant to be served over an HTTP server.\n" +
          "  Opening index.html over file:// won't work.\n"
      )
    );
  });
});
```

- 新建文件 `build/webpack.prod.micro.conf.js`

```js
const config = require("../config");
const prodWebpackConfig = require("./webpack.prod.conf");
const utils = require("./utils");

module.exports = {
  ...prodWebpackConfig,
  entry: {
    index: [utils.resolve("src/index.jsx")]
  },
  output: {
    path: config.build.assetsRoot,
    filename: "js/[name].[hash].js",
    chunkFilename: "js/[id].[chunkhash].js",
    library: "fms-base-front",
    libraryTarget: "umd",
    publicPath: `/fms-base-front/`
  }
};
```

- 修改文件 `build/webpack.prod.conf.js`

```js
// ...
+ const EntryWebpackPlugin = require('@dzg/entry-webpack-plugin');
// ...
const webpackConfig = merge(baseWebpackConfig, {
  // ...
  plugins: [
    // ...
    new HtmlWebpackPlugin({
      filename: process.env.NODE_ENV === 'testing' ? 'index.html' : config.build.index,
      template: config.build.htmlTemplate,
      title: config.common.htmlTile,
      _timeStamp: new Date().getTime(),
-     fmsFrontContext: '/fms-front',
-     fmsCrmFrontContext: '/fms-crm-front',
-     inject: true,
+     inject: false,
      minify: {
        removeComments: true,
        collapseWhitespace: true,
        removeAttributeQuotes: true,
        // more options:
        // https://github.com/kangax/html-minifier#options-quick-reference
      },
      // necessary to consistently work with multiple chunks via CommonsChunkPlugin
      chunksSortMode: 'dependency',
    }),
    new MiniCssExtractPlugin({
      filename: 'css/[name].[contenthash].css',
    }),
+   new EntryWebpackPlugin({
+     entryName: 'index',
+     moduleName: 'fms-base-front',
+   }),
  ],
});

// ...

```

- 修改文件 `build/postcss.config.js`

```js
module.exports = {
  plugins: {
    'postcss-preset-env': {},
    'autoprefixer': {},
    'cssnano': {},
+   '@dzg/postcss-plugin-add-scope': {
+     moduleName: 'fms-base-front'
+   }
  }
}
```

- 修改文件 `.babelrc.js`

```js
module.exports = {
  // ...
  "plugins": [
+   ["@dzg/babel-plugin-add-scope", {
+     filePath: 'src/index.jsx',
+     moduleName: 'fms-base-front'
+   }],
    // ...
  ],
  "env": {
    "test": {
      "plugins": [
        "istanbul"
      ]
    },
    "production": {
      "plugins": [
        "transform-remove-console"
      ]
    }
  }
}

```

> 注意 ⚠️：`.babelrc.js`中的`@dzg/babel-plugin-add-scope`插件必须放在插件列表的首位；`@dzg/babel-plugin-add-scope`、`EntryWebpackPlugin`、`@dzg/postcss-plugin-add-scope` 中的`moduleName`必须保持一致，并与框架工程(`gm-front`)`register`方法中的模块名对应

# 入口

- 新建根结点组件`src/root.jsx`

```js
import "@dzg/olymc/lib/olym/styles/common.less";
import React, { Component } from "react";
import { Router, Route, IndexRoute, hashHistory } from "./router/index.js";
import appRoutes from "./routes";
import { getCurrentPageFromQuery } from "./util/HistoryHelper";
import "./jquery/jquery-vendor";
//顶层路由
import app from "./app";

import moment from "moment";
// 推荐在入口文件全局设置 locale
import "moment/locale/zh-cn";
moment.locale("zh-cn");

import AppRoutes from "./routes";

import { applyMiddleware, createStore, compose } from "redux";
import { Provider } from "react-redux";
import thunk from "redux-thunk";
import { createLogger } from "redux-logger";
import reducer from "./reducers";

const middleware = [thunk];
if (process.env.NODE_ENV !== "production") {
  middleware.push(createLogger());
}

const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;
const store = createStore(
  reducer,
  composeEnhancers(applyMiddleware(...middleware))
);

const getMainPage = props => {
  const { location } = props;
  let params = new URLSearchParams(location.search);

  let { pathname } = getCurrentPageFromQuery({
    current: params.get("current"),
    parentId: params.get("parentId"),
    title: params.get("title"),
    defaultViewKey: params.get("defaultViewKey")
  });

  let route = appRoutes.find(o => o.path === pathname);

  const Component = route.component;
  return <Component {...props} />;
};

export default class Root extends Component {
  render() {
    return (
      <Provider store={store}>
        <Router history={hashHistory}>
          <Route component={app}>
            {this.props.frameRoutePrefix && (
              <Route
                path={this.props.frameRoutePrefix}
                key={this.props.frameRoutePrefix}
                component={getMainPage}
              />
            )}
            {appRoutes.map(route => (
              <Route
                path={route.path}
                key={route.path}
                component={route.component}
              />
            ))}
          </Route>
        </Router>
      </Provider>
    );
  }
}
```

> 注意 ⚠️： 基本上是由`src/main.jsx`复制而来，修改最下方的 reactDOM.render 调用，改为导出一个组件，该组件会被`src/index.jsx`调用。

```js
{
  this.props.frameRoutePrefix && (
    <Route
      path={this.props.frameRoutePrefix}
      key={this.props.frameRoutePrefix}
      component={getMainPage}
    />
  );
}
```

> 上面这段用来匹配框架页路由

- 新建路由表`src/routes.jsx`

```js
import CustomerFeeRateManage from "../components/pages/CustomerFeeRateManage/index";
import FeeItemManage from "../components/pages/Fee/FeeItemManage/index";
import FloatRate from "../components/pages/FloatRate/FloatRate";
import BankAccountManage from "../containers/BankAccountManage/BankAccountManage";
import InvoiceTypes from "../components/pages/BaseInfo/Enterprise/InvoiceTypes";
import BaseServiceTypeList from "../components/pages/BaseInfo/serviceType/BaseServiceTypeList";
import BusinessDate from "../components/pages/BusinessDate/BusinessDate";
import CustomerType from "../components/pages/CustomerType";
import CurrencyManage from "../components/pages/CurrencyManage/index";
import SettleTypes from "../components/pages/BaseInfo/CommonBusiness/SettleTypes";
import FeeCategoryManage from "../components/pages/Fee/FeeCategoryManage/index";
import PackageTypes from "../components/pages/BaseInfo/CommonBusiness/PackageTypes";
import BaseCountry from "../components/pages/eair/BaseCountry";
import BaseCity from "../components/pages/eair/BaseCity";
import ProcessingStatus from "../components/pages/ProcessingStatus/index";
import Vessels from "../components/pages/BaseInfo/SeaBusiness/Vessels";
import BaseSeaPorts from "../components/pages/sea/BasePorts";
import BaseSeaRoutes from "../components/pages/sea/BaseSeaRoutes";
import BaseAirport from "../components/pages/eair/BaseAirport";
import BaseAirRoutes from "../components/pages/eair/BaseAirRoutes";
import BaseFlight from "../components/pages/eair/BaseFlight";
import BaseAirWays from "../components/pages/eair/BaseAirWays";
import EnterpriseCodeManage from "../components/pages/EnterpriseCodeManage/index";
import VoucherwordsManage from "../components/pages/Voucherwords/index";
import AccountSubject from "../components/pages/AccountSubject/index";
import BusstypeacctidsManage from "../components/pages/Busstypeacctids/index";
import FinanceCode from "../components/pages/FinanceCode/FinanceCode";
import GoodsSubjectCorresponding from "../components/pages/GoodsSubjectCorresponding/GoodsSubjectCorresponding";

const appRoutes = [
  {
    path: "/customerFeeRateManage",
    title: "费用模板管理",
    component: CustomerFeeRateManage
  },
  {
    path: "/feeItemManage",
    title: "费用项目管理",
    component: FeeItemManage
  },
  {
    path: "/floatRate",
    title: "浮动汇率",
    component: FloatRate
  },
  {
    path: "/bankAccountManage",
    title: "银行账户管理",
    component: BankAccountManage
  },
  {
    path: "/BaseInfo/Enterprise/InvoiceTypes",
    title: "发票类别",
    component: InvoiceTypes
  },
  {
    path: "/BusinessDate",
    title: "业务日期",
    component: BusinessDate
  },
  {
    path: "/BaseInfo/serviceType/BaseServiceTypeList",
    title: "服务类型",
    component: BaseServiceTypeList
  },
  {
    path: "/CustomerType",
    title: "客户类型",
    component: CustomerType
  },
  {
    path: "/currencyManage",
    title: "币别信息",
    component: CurrencyManage
  },
  {
    path: "/BaseInfo/CommonBusiness/SettleTypes",
    title: "结算类型",
    component: SettleTypes
  },
  {
    path: "/feeCategoryManage",
    title: "费用分类管理",
    component: FeeCategoryManage
  },
  {
    path: "/BaseInfo/CommonBusiness/PackageTypes",
    title: "包装类型",
    component: PackageTypes
  },
  {
    path: "/eair/BaseCountry",
    title: "国家",
    component: BaseCountry
  },
  {
    path: "/eair/BaseCity",
    title: "城市",
    component: BaseCity
  },
  {
    path: "/ProcessingStatus",
    title: "处理中状态",
    component: ProcessingStatus
  },
  {
    path: "/BaseInfo/SeaBusiness/Vessels",
    title: "船舶信息",
    component: Vessels
  },
  {
    path: "/sea/BasePorts",
    title: "海运港口",
    component: BaseSeaPorts
  },
  {
    path: "/sea/baseSeaRoutes",
    title: "海运航线",
    component: BaseSeaRoutes
  },
  {
    path: "/eair/BaseAirport",
    title: "空运机场",
    component: BaseAirport
  },
  {
    path: "/eair/BaseAirRoutes",
    title: "空运航线",
    component: BaseAirRoutes
  },
  {
    path: "/eair/BaseFlight",
    title: "航班信息",
    component: BaseFlight
  },
  {
    path: "/eair/BaseAirWays",
    title: "航司代码",
    component: BaseAirWays
  },
  {
    path: "/enterpriseCodeManage",
    title: "企业编码",
    component: EnterpriseCodeManage
  },
  {
    path: "/voucherwordsManage",
    title: "凭证字管理",
    component: VoucherwordsManage
  },
  {
    path: "/accountSubject",
    title: "会计科目管理",
    component: AccountSubject
  },
  {
    path: "/busstypeacctidsManage",
    title: "业务科目对应关系",
    component: BusstypeacctidsManage
  },
  {
    path: "/financeCode",
    title: "职员相关财务代码",
    component: FinanceCode
  },
  {
    path: "/goodsSubjectCorresponding",
    title: "业务类型科目代码",
    component: GoodsSubjectCorresponding
  }
];

export default appRoutes;
```

> 该文件导出一个数组，被根组件`render`方法调用。

- 新建入口 `src/index.jsx`

```js
import React from 'react';
import ReactDOM from 'react-dom';
import singleSpaReact from 'single-spa-react';

import Root from './root';

export const getLifeCycles = function(getRootDom) {
  const reactLifeCycles = singleSpaReact({
    React,
    ReactDOM,
    rootComponent: spa => {
      return <Root {...spa.customProps}/>;
    },
    domElementGetter: () => {
      // 上层 react render 可能导致本次挂载的dom对象!==上次挂载的dom对象（即使看上去两者似乎一致），因此每次需要实时获取 
      return getRootDom();
    },
  });

  return {
    bootstrap: [reactLifeCycles.bootstrap],
    mount: [reactLifeCycles.mount],
    unmount: [reactLifeCycles.unmount],
    unload: [reactLifeCycles.unload]
  }
}

export const render = function(dom) {
  ReactDOM.render(<Root />, dom);
};


```

> `getLifecycles`方法被框架工程（`gm-front`）注册时调用，`render`被子工程的`index.html`调用

- 修改 `src/index.html`

> 由于子工程入口需要被主工程import，output.libraryTarget 选择了umd的方式，子工程的index.html也需要使用import替代原来的<script>引入方式。

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
    <meta name="renderer" content="webkit">
    <META HTTP-EQUIV="Pragma" CONTENT="no-cache">
    <META HTTP-EQUIV="Cache-Control" CONTENT="no-cache">
    <META HTTP-EQUIV="Expires" CONTENT="0">
    <title><%= htmlWebpackPlugin.options.title %></title>
-   <!--[if lt IE 10]>
-   <script src="./static/assets/shim.js?v=1"></script>
-   <![endif]-->
-   <script >
-       var frontContext = "<%= htmlWebpackPlugin.options.frontContext %>"
-       var fmsFrontContext = "<%= htmlWebpackPlugin.options.fmsFrontContext %>"
-   </script>
    <script src="./static/common/ga.js"></script>
+   <% htmlWebpackPlugin.files.css.forEach(function(css){ %>
+   <link rel="stylesheet" href="<%= css %>" rel="stylesheet">
+   <% }); %>
-   <script src="./static/common/common.js?v=<%= htmlWebpackPlugin.options._timeStamp %>"></script>
-   <script src="./static/common/rule.js?v=<%= htmlWebpackPlugin.options._timeStamp %>"></script>
-   <link rel="stylesheet" href="./static/style/common.css">
</head>
<body style="background: #FFFFFF">
<div id="app"></div>
+   <script src='./static/common/system@6.0.0/system.js'></script>
+   <script src='./static/common/system@6.0.0/use-default.js'></script>
+   <script>
+       window.SystemJS = window.System;
+       var scripts = '<%= htmlWebpackPlugin.files.js %>'.split(',');
+       var entry = scripts.pop();

+       Promise.all(scripts.map(js => SystemJS.import(js))).then(function () {
+           SystemJS.import(entry).then(function (source) {
+               source.render(document.getElementById('app'));
+           })
+       });
+   </script>
<!-- built files will be auto injected -->
</body>
</html>

```

# 其他修改点

> 改造后的子工程是以js bundle的形式被import到主工程并调用，所以子工程到一切全局作用域上到操作都会反馈到主工程。


- 在html中直接<link />到`static`下的样式文件->转移到`src`下 在`Root.jsx`中`import`
- `static`下到全局js，改为js模块，并替换调用的地方。
- 部分组件会从url上获取参数，改造后window.location取到的是主工程到url，需要看情况修改(window.open方式打开的详情页不受影响)。
- 部分组件会往window对象上挂变量，需要看情况修改(window.open方式打开的详情页不受影响)。
- ...

