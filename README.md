# Webpack Cheat Sheet

## Installation and Setup

### Installation
```bash
# Create new project
mkdir webpack-project && cd webpack-project
npm init -y

# Install webpack
npm install --save-dev webpack webpack-cli

# Install webpack dev server
npm install --save-dev webpack-dev-server

# Global installation (not recommended)
npm install -g webpack webpack-cli
```

### Basic Project Structure
```text
webpack-project/
├── src/
│   ├── index.js
│   ├── components/
│   └── styles/
├── dist/
├── webpack.config.js
├── package.json
└── node_modules/
```

## Configuration

### Basic webpack.config.js
```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  // Entry point
  entry: './src/index.js',
  
  // Output configuration
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'bundle.js',
    clean: true, // Clean dist folder before each build
  },
  
  // Development server
  devServer: {
    static: './dist',
    hot: true,
    port: 3000,
    open: true,
  },
  
  // Module rules (loaders)
  module: {
    rules: [
      {
        test: /\.css$/i,
        use: ['style-loader', 'css-loader'],
      },
      {
        test: /\.(png|svg|jpg|jpeg|gif)$/i,
        type: 'asset/resource',
      },
      {
        test: /\.(woff|woff2|eot|ttf|otf)$/i,
        type: 'asset/resource',
      },
    ],
  },
  
  // Plugins
  plugins: [
    new HtmlWebpackPlugin({
      template: './src/index.html',
    }),
  ],
  
  // Mode
  mode: 'development',
};
```

### Multiple Entry Points
```javascript
module.exports = {
  entry: {
    index: './src/index.js',
    print: './src/print.js',
  },
  output: {
    filename: '[name].bundle.js',
    path: path.resolve(__dirname, 'dist'),
  },
};
```

### Environment-based Configuration
```javascript
// webpack.common.js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  entry: {
    app: './src/index.js',
  },
  plugins: [
    new HtmlWebpackPlugin({
      title: 'Production',
    }),
  ],
  output: {
    filename: '[name].bundle.js',
    path: path.resolve(__dirname, 'dist'),
    clean: true,
  },
};

// webpack.dev.js
const { merge } = require('webpack-merge');
const common = require('./webpack.common.js');

module.exports = merge(common, {
  mode: 'development',
  devtool: 'inline-source-map',
  devServer: {
    static: './dist',
  },
});

// webpack.prod.js
const { merge } = require('webpack-merge');
const common = require('./webpack.common.js');

module.exports = merge(common, {
  mode: 'production',
  devtool: 'source-map',
});
```

## Essential CLI Commands

### Basic Commands
```bash
# Build for development
npx webpack --mode development

# Build for production
npx webpack --mode production

# Watch mode
npx webpack --watch

# Start development server
npx webpack serve

# Analyze bundle
npx webpack --analyze

# Build with specific config
npx webpack --config webpack.prod.js
```

### Package.json Scripts
```json
{
  "scripts": {
    "build": "webpack --mode production",
    "dev": "webpack --mode development",
    "start": "webpack serve --mode development",
    "watch": "webpack --watch",
    "analyze": "webpack-bundle-analyzer dist/main.js"
  }
}
```

## Loaders

### CSS Loaders
```javascript
module.exports = {
  module: {
    rules: [
      // Basic CSS
      {
        test: /\.css$/i,
        use: ['style-loader', 'css-loader'],
      },
      
      // CSS with PostCSS
      {
        test: /\.css$/i,
        use: [
          'style-loader',
          'css-loader',
          'postcss-loader',
        ],
      },
      
      // SCSS/Sass
      {
        test: /\.s[ac]ss$/i,
        use: [
          'style-loader',
          'css-loader',
          'sass-loader',
        ],
      },
      
      // Less
      {
        test: /\.less$/i,
        use: [
          'style-loader',
          'css-loader',
          'less-loader',
        ],
      },
    ],
  },
};

// Install required packages
npm install --save-dev style-loader css-loader
npm install --save-dev sass-loader sass
npm install --save-dev less-loader less
npm install --save-dev postcss-loader postcss
```

### JavaScript Loaders
```javascript
module.exports = {
  module: {
    rules: [
      // Babel for JavaScript
      {
        test: /\.(?:js|mjs|cjs)$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: [
              ['@babel/preset-env', { targets: "defaults" }]
            ]
          }
        }
      },
      
      // TypeScript
      {
        test: /\.tsx?$/,
        use: 'ts-loader',
        exclude: /node_modules/,
      },
      
      // ESLint
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: ['babel-loader', 'eslint-loader'],
      },
    ],
  },
  resolve: {
    extensions: ['.tsx', '.ts', '.js'],
  },
};

// Install packages
npm install --save-dev babel-loader @babel/core @babel/preset-env
npm install --save-dev typescript ts-loader
npm install --save-dev eslint-loader eslint
```

### Asset Loaders
```javascript
module.exports = {
  module: {
    rules: [
      // Images
      {
        test: /\.(png|svg|jpg|jpeg|gif)$/i,
        type: 'asset/resource',
        generator: {
          filename: 'images/[hash][ext][query]'
        }
      },
      
      // Fonts
      {
        test: /\.(woff|woff2|eot|ttf|otf)$/i,
        type: 'asset/resource',
        generator: {
          filename: 'fonts/[hash][ext][query]'
        }
      },
      
      // Data files
      {
        test: /\.(csv|tsv)$/i,
        use: ['csv-loader'],
      },
      {
        test: /\.xml$/i,
        use: ['xml-loader'],
      },
      
      // Inline small assets
      {
        test: /\.(png|jpg|gif)$/i,
        type: 'asset',
        parser: {
          dataUrlCondition: {
            maxSize: 8 * 1024, // 8kb
          },
        },
      },
    ],
  },
};
```

## Essential Plugins

### HTML Plugin
```javascript
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  plugins: [
    new HtmlWebpackPlugin({
      title: 'My App',
      template: './src/index.html',
      filename: 'index.html',
      inject: 'body',
      minify: {
        removeComments: true,
        collapseWhitespace: true,
        removeAttributeQuotes: true,
      },
    }),
    
    // Multiple HTML files
    new HtmlWebpackPlugin({
      filename: 'admin.html',
      template: './src/admin.html',
      chunks: ['admin'],
    }),
  ],
};

npm install --save-dev html-webpack-plugin
```

### CSS Extraction Plugin
```javascript
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  plugins: [
    new MiniCssExtractPlugin({
      filename: '[name].[contenthash].css',
      chunkFilename: '[id].[contenthash].css',
    }),
  ],
  module: {
    rules: [
      {
        test: /\.css$/i,
        use: [MiniCssExtractPlugin.loader, 'css-loader'],
      },
    ],
  },
};

npm install --save-dev mini-css-extract-plugin
```

### Bundle Analyzer
```javascript
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin({
      analyzerMode: 'static',
      openAnalyzer: false,
      reportFilename: 'bundle-report.html',
    }),
  ],
};

npm install --save-dev webpack-bundle-analyzer
```

### Clean Plugin
```javascript
const { CleanWebpackPlugin } = require('clean-webpack-plugin');

module.exports = {
  plugins: [
    new CleanWebpackPlugin(),
  ],
};

npm install --save-dev clean-webpack-plugin
```

### Define Plugin (Environment Variables)
```javascript
const webpack = require('webpack');

module.exports = {
  plugins: [
    new webpack.DefinePlugin({
      'process.env.NODE_ENV': JSON.stringify('production'),
      'process.env.API_URL': JSON.stringify('https://api.example.com'),
    }),
  ],
};
```

## Development Server

### DevServer Configuration
```javascript
module.exports = {
  devServer: {
    static: {
      directory: path.join(__dirname, 'dist'),
    },
    compress: true,
    port: 3000,
    hot: true,
    open: true,
    historyApiFallback: true,
    
    // Proxy API calls
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        pathRewrite: {
          '^/api': '',
        },
      },
    },
    
    // Custom headers
    headers: {
      'Access-Control-Allow-Origin': '*',
    },
    
    // Host configuration
    host: '0.0.0.0',
    allowedHosts: 'all',
  },
};
```

### Hot Module Replacement
```javascript
// webpack.config.js
module.exports = {
  devServer: {
    hot: true,
  },
  plugins: [
    new webpack.HotModuleReplacementPlugin(),
  ],
};

// In your JavaScript code
if (module.hot) {
  module.hot.accept('./library.js', function() {
    console.log('Accepting the updated library module!');
    // Re-render or update your app
  });
}
```

## Optimization

### Code Splitting
```javascript
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
        common: {
          minChunks: 2,
          chunks: 'all',
          enforce: true,
        },
      },
    },
  },
};

// Dynamic imports for code splitting
import('./module.js')
  .then(module => {
    // Use the module
  });

// Async component loading
const AsyncComponent = React.lazy(() => import('./AsyncComponent'));
```

### Minification
```javascript
const TerserPlugin = require('terser-webpack-plugin');
const CssMinimizerPlugin = require('css-minimizer-webpack-plugin');

module.exports = {
  optimization: {
    minimize: true,
    minimizer: [
      new TerserPlugin({
        terserOptions: {
          format: {
            comments: false,
          },
        },
        extractComments: false,
      }),
      new CssMinimizerPlugin(),
    ],
  },
};

npm install --save-dev terser-webpack-plugin css-minimizer-webpack-plugin
```

### Bundle Analysis and Optimization
```javascript
// Tree shaking (automatic with ES6 modules)
module.exports = {
  mode: 'production', // Enables tree shaking
  optimization: {
    usedExports: true,
    sideEffects: false, // or array of files with side effects
  },
};

// Package.json sideEffects
{
  "sideEffects": false,
  // or
  "sideEffects": ["*.css", "*.scss"]
}
```

## Advanced Configuration

### Module Federation (Webpack 5)
```javascript
const ModuleFederationPlugin = require('@webpack/ModuleFederationPlugin');

module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: 'host',
      remotes: {
        remote: 'remote@http://localhost:3001/remoteEntry.js',
      },
    }),
    
    // For the remote application
    new ModuleFederationPlugin({
      name: 'remote',
      filename: 'remoteEntry.js',
      exposes: {
        './Button': './src/Button',
      },
    }),
  ],
};
```

### Custom Loaders
```javascript
// custom-loader.js
module.exports = function(source) {
  // Transform the source code
  return `export default ${JSON.stringify(source)}`;
};

// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.custom$/,
        use: path.resolve(__dirname, 'custom-loader.js'),
      },
    ],
  },
};
```

### Custom Plugins
```javascript
class MyPlugin {
  apply(compiler) {
    compiler.hooks.emit.tapAsync('MyPlugin', (compilation, callback) => {
      console.log('This is an example plugin!');
      // Manipulate compilation
      callback();
    });
  }
}

module.exports = {
  plugins: [
    new MyPlugin(),
  ],
};
```

## Performance Optimization

### Production Configuration
```javascript
const path = require('path');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const TerserPlugin = require('terser-webpack-plugin');
const CssMinimizerPlugin = require('css-minimizer-webpack-plugin');

module.exports = {
  mode: 'production',
  devtool: 'source-map',
  
  output: {
    filename: '[name].[contenthash].js',
    chunkFilename: '[name].[contenthash].js',
    path: path.resolve(__dirname, 'dist'),
    clean: true,
  },
  
  optimization: {
    minimize: true,
    minimizer: [new TerserPlugin(), new CssMinimizerPlugin()],
    
    splitChunks: {
      chunks: 'all',
      cacheGroups: {
        default: {
          minChunks: 2,
          priority: -20,
          reuseExistingChunk: true,
        },
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          priority: -10,
          reuseExistingChunk: true,
        },
      },
    },
    
    runtimeChunk: 'single',
  },
  
  plugins: [
    new MiniCssExtractPlugin({
      filename: '[name].[contenthash].css',
      chunkFilename: '[id].[contenthash].css',
    }),
  ],
};
```

### Bundle Size Analysis
```bash
# Install bundle analyzer
npm install --save-dev webpack-bundle-analyzer

# Add script to package.json
{
  "scripts": {
    "analyze": "npx webpack-bundle-analyzer dist/main.js"
  }
}

# Generate and analyze
npm run build
npm run analyze
```

## Common Patterns

### React Setup
```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  entry: './src/index.js',
  
  module: {
    rules: [
      {
        test: /\.(js|jsx)$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: [
              '@babel/preset-env',
              '@babel/preset-react'
            ]
          }
        }
      },
      {
        test: /\.css$/,
        use: ['style-loader', 'css-loader']
      }
    ]
  },
  
  resolve: {
    extensions: ['.js', '.jsx']
  },
  
  plugins: [
    new HtmlWebpackPlugin({
      template: './public/index.html'
    })
  ]
};

// Install dependencies
npm install --save-dev @babel/preset-react
```

### Vue.js Setup
```javascript
const { VueLoaderPlugin } = require('vue-loader');

module.exports = {
  module: {
    rules: [
      {
        test: /\.vue$/,
        loader: 'vue-loader'
      },
      {
        test: /\.js$/,
        loader: 'babel-loader'
      },
      {
        test: /\.css$/,
        use: [
          'vue-style-loader',
          'css-loader'
        ]
      }
    ]
  },
  plugins: [
    new VueLoaderPlugin()
  ]
};

npm install --save-dev vue-loader vue-template-compiler
```

## Troubleshooting

### Common Issues
```bash
# Clear cache
rm -rf node_modules/.cache

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install

# Debug webpack build
npx webpack --stats verbose

# Check webpack version conflicts
npm ls webpack
```

### Performance Debugging
```javascript
// Enable detailed timing
module.exports = {
  profile: true,
  stats: {
    timings: true,
  },
};

// Webpack Bundle Analyzer for bundle size issues
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  plugins: [
    new BundleAnalyzerPlugin()
  ]
};
```

### Memory Issues
```bash
# Increase Node.js memory limit
node --max-old-space-size=8192 node_modules/webpack/bin/webpack.js

# Add to package.json scripts
{
  "scripts": {
    "build": "node --max-old-space-size=8192 node_modules/webpack/bin/webpack.js"
  }
}
```

## Best Practices

### Configuration Organization
```text
1. Separate configurations for different environments
2. Use webpack-merge for combining configs
3. Extract common configuration
4. Use environment variables for dynamic config
5. Keep sensitive data in environment files
```

### Performance Best Practices
```text
1. Use appropriate source maps for each environment
2. Enable tree shaking in production
3. Split code into chunks appropriately
4. Use content hashes for long-term caching
5. Minimize bundle sizes with proper loaders
6. Lazy load routes and components
```

### Development Workflow
```text
1. Use webpack-dev-server for development
2. Enable hot module replacement
3. Configure proper proxy for API calls
4. Use meaningful naming conventions
5. Monitor bundle sizes regularly
```

## Official Documentation

- [Webpack Documentation](https://webpack.js.org/)
- [Webpack Configuration](https://webpack.js.org/configuration/)
- [Webpack Loaders](https://webpack.js.org/loaders/)
- [Webpack Plugins](https://webpack.js.org/plugins/)
- [Webpack Dev Server](https://webpack.js.org/configuration/dev-server/)
- [Webpack Guides](https://webpack.js.org/guides/)
- [Webpack API](https://webpack.js.org/api/)
- [Awesome Webpack](https://github.com/webpack-contrib/awesome-webpack)