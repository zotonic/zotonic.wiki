#Introduction
Zotonic uses ImageMagick tools to manipulate images and "z_media_preview" module provides an api to do so. In this post we will look at how handle file uploads and convert images to different sizes.

#File Upload
Following is a simple form that can be used to upload a file. Note that our delegate is "controller_upload".

        {% wire id="file_upload" type=" postback={fileupload} delegate="controller_upload" %}

        <form id="file_upload" name="image_upload" method="POST" action="postback">
            <input type="file" id="upload_file" name="upload_file" id="upload_file"/>
            <button type="submit" id="i_submit" >{_ Upload file _}</button>
        </form>

So, now we write our controller_upload to handle the file upload. Following is the only function that we will need to add in our controller.


    event(#submit{message={fileupload}}, Context) ->
        io:format("DEBUG : Uploading File ~n"),
        Upload_File = z_context:get_q("upload_file", Context),
        case Upload_File of
            #upload{filename=FileName, tmpfile=TmpFile} ->
                SavePath = "/tmp/"

                io:format("DEBUG: Convering and Saving Image~n"),
                %% save images in different sizes using ImageMagick.
                z_media_preview:convert(TmpFile, SavePath++FileName, [{width, 100}, {height, 100}], Context);

            _ ->
                io:format("ERROR: Upload error!~n")
    end.

Lets analyze this step by step:
- When we upload the file, the event function of the delegate is invoked.
- In the event fuction we extract the "upload_file" from the context. Note: "upload_file" is the name of our file input tag in the form.
- This will give back an "upload" record from which extract the file (TmpFile) and the filename (Filename).
- Now we use the "convert" function from z_media_preview module. It takes four arguments : 
    - 1st arg : Uploaded file.
    - 2nd arg : path where to save the file after convert is done with is work. Note : one need to specify the name of file also in the path. eg /tmp/upload.jpg
    - 3rd arg : here we specify the filters (list of tuples) that we wish to apply to the image.
    - 4th arg : Context.
