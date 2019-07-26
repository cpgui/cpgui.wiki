# Getting started

## Create module

1. Create a new folder in the modules folder
2. Create a `index.rb` file and paste this template:

    ```Ruby
    # frozen_string_literal: true

    # Test module for the cpgui
    class TestModule
      include CPGUI::AppModule

      def on_enable
        send Rainbow('Enabling test module...').yellow
        send Rainbow('Successfully enabled test module!').green
      end

      def on_disable
        send Rainbow('Disabling test module...').yellow
        send Rainbow('Successfully disabled test module!').green
      end

      def version
        'Alpha 0.0.1'
      end

      def prefix
        Rainbow('[TestModule] ').green
      end
    end
    ```

3. Change `TestModule` to your class name.
4. Your module was created successfully. Test it using `modules` in the console!

## Add commands

1. Create a new file with the name `commands.rb` in your folder and paste this code:

    ```Ruby
    # frozen_string_literal: true

    # Main module for the cpgui
    class TestModule
      def console(command, _args)
        return false unless command.casecmp? 'test'

        send 'Test!'
        true
      end
    end
    ```

2. Change `TestModule` to your module name.
3. Add your commands and remove the test command.
