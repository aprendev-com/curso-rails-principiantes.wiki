## COMANDOS INSTALACIÓN:

1. Instalando Brew

```/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"```

2. Instalando Rbenv

```brew install rbenv ruby-build```

```echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.zshrc```

```source ~/.zshrc```

3. Instalando Ruby

```rbenv install 3.1.1```

```rbenv global 3.1.1```

```source ~/.zshrc```

4. Instalando Rails

```gem install rails```

```rbenv rehash```

5. Instalando Postgresql

```brew install postgresql```

```brew services start postgresql```