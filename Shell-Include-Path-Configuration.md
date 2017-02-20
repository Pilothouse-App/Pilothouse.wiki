The `pilothouse` and `wp` commands, located in the project's `bin` directory, need to be added to your shell's include path so that you can run them from anywhere.

Unless you've installed an alternate shell, this means you would add the following to your ~/.bash_profile file:

    PATH="${HOME}/pilothouse/bin:$PATH"

Adjust the path to match where you have installed Pilothouse, and keep in mind that the shell config file may not yet exist on your system, so you'll need to create it first if that's the case.

If you've installed an alternate shell, you'll need to find out what configuration files are used by your chosen shell, and edit those instead. For instance, if you're using ZSH, you might edit `~/.zshrc`.