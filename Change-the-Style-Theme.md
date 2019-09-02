As we are currently using the great [Ant Design](https://ant.design/) library we might sill need to change the default theme they provide to our expectations. Therefore this simple guide will help you doing this in the running project or in any new project. So let's head away with the first requirement.

1. Install [**Less**](http://lesscss.org/) by using the following command `npm install less -g`. This will install the less compiler we need globally on our machine.

2. Assuming you are in your projects root folder now, we move into the `node_modules/antd/dist` and create there a new file called `my-theme.less`. **Hint** from the commandline you can do this with the `touch` command.

3. Next we make our adjustments based on the [Official Documentation](https://ant.design/docs/react/customize-theme) and then save the file. For example the file could look like this:
```less
@import "./antd.less";   // Import Ant Design styles by less entry

@primary-color: #d228e9;                         // primary color for all components
@link-color: #1890ff;                            // link color
@success-color: #52c41a;                         // success state color
@warning-color: #faad14;                         // warning state color
@error-color: #f5222d;                           // error state color
@font-size-base: 40px;                           // major text font size
@heading-color: rgba(0, 0, 0, .85);              // heading text color
@text-color: rgba(0, 0, 0, .65);                 // major text color
@text-color-secondary : rgba(0, 0, 0, .45);      // secondary text color
@disabled-color : rgba(0, 0, 0, .25);            // disable state color
@border-radius-base: 4px;                        // major border radius
@border-color-base: #d9d9d9;                     // major border color
@box-shadow-base: 0 2px 8px rgba(0, 0, 0, .15);  // major shadow for layers
```

4. After we made our changes we execute the following command in the current location we are in (should be still in `node_modules`). The command will compile the less to plain css. 
```bash
lessc --js my-theme.less ../../../src/style/custom-antd.css
```
**Notice**: You may need to adjust the project path fitting to your project. However, for this project the path should work like this.

5. Now we can `import` the `custom-antd.css` inside our main css file instead of the official css file. This will override the defaults and keep all other things untouched.