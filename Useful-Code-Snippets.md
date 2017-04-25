### Make Any '\<form\>' an ajax-form
> Add the following

    <script>
    $("#formID").ajaxForm(function(message){
        toastr.info(message);
        setTimeout(function(){
            location.reload(true);
        }, 1500);
    });
    </script>

### Bower/Grunt install
> Run the following

    sudo apt-get install npm
    cd ~/uber/sideboard/plugins/uber
    sudo npm install -g bower
    npm install grunt # Possibly unnecessary?
    sudo npm install -g grunt-cli
    sudo ln -s /usr/bin/nodejs /usr/bin/node
    bower install
    npm install grunt-bower-concat # Fails on Windows, see note below
    grunt

### The Apply Node command
> When upgrading Reggie the Registration system you can use the following sh file

    uber/puppet/apply_node.sh localhost

Once completed use `sep reset_uber_db` to drop all the database tables