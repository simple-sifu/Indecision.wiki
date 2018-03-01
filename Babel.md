# Definition
Converts JSX to Javascript

# Install
create package.json
npm install -g babel-cli@6.24.1
npm install babel-preset-react@6.24.1 babel-preset-env@1.5.2


# Execute
babel src/app.js --out-file=public/scripts/app.js --presets=env,react --watch