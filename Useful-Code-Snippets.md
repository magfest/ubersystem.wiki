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