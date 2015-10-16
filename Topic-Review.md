# Sinatra Basic Forms Topic Review

### Learning Objectives

1. Create `edit` and `update` actions in a Sinatra Application.
2. Use nested params to update our models. 
3. BONUS - use Method::OverRide to use the correct HTTP action for an update

### SETUP

Before the lab-review begins:

+ Run bundle install, `rake db:migrate`, `rake db:migrate SINATRA_ENV=test`, and `rake db:seed`. 
+ Create a file in the `view/songs` directory called `edit.erb`. Build out a shell of an html form.

```erb
<!-- views/songs/edit.erb -->
     <form action="/songs/<%= @songs.id %>"method="POST">
        <label for="song-title">Song Title</label>
        <input type="text" id="song-title"><br>
        <label for="artist-name">Artist Name</label>
        <input type="text" id="artist-name"><br>
        <label for="album-name">Album Name</label>
        <input type="text" id="album-name"><br>
        <label for="genre-name">Genre Name</label>
        <input type="text" id="genre-name"><br>
        <label for="song-length">Song Length</label>
        <input type="text" id="song-length"><br>
        
        <button type="submit">Save Changes</button>
      </form> 
```

+ Create routes in app.rb to handle rendering and submission of this form.

```ruby
  get '/songs/:id/edit' do
    @song = Song.find(params[:id])
    erb :'songs/edit'
  end

  post '/songs/:id' do

  end
```

### Review

For this lab, we can use the specs as a guide as well as testing the functionality in our browser. We're setup to render a form, but the values should be pre-populated. Update the values and names on our form so that the data will be nested in params.

```erb
      <form action="/songs/<%= @song.id %>" method="POST">
        <label for="song-title">Song Title</label>
        <input type="text" name="song[title]" value="<%= @song.title %>" id="song-title"><br>
        <label for="artist-name">Artist Name</label>
        <input type="text" name="song[artist]" value="<%= @song.artist %>" id="artist-name"><br>
        <label for="album-name">Album Name</label>
        <input type="text" name="song[album]" value="<%= @song.album %>" id="album-name"><br>
        <label for="genre-name">Genre Name</label>
        <input type="text" name="song[genre]" value="<%= @song.genre %>" id="genre-name"><br>
        <label for="song-length">Song Length</label>
        <input type="text" name="song[length]" value="<%= @song.length %>" id="song-length"><br>
        
        <button type="submit">Save Changes</button>
      </form>
```

+ This will send  post request to `/songs/:id`. First, we need to find the song we're updating by that ID, then update it and pass it in our nested song params. We can then pass in our nested form data and redirect to that song's show page. 

```ruby
  post '/songs/:id' do
    @song = Song.find(params[:id])
    @song.update(params[:song])
    redirect "/songs/#{params[:id]}"
  end
```

### BONUS

We're not using the correct HTTP verb. This should really be a patch request. Sinatra let's us do this by adding a hidden input field to our form. 

```erb
      <form action="/songs/<%= @song.id %>" method="POST">
        <input type="hidden" name="_method" value="PATCH"/>
```

We can then change our action in the controller from `post` to `patch`. 

```ruby
  patch '/songs/:id' do
    @song = Song.find(params[:id])
    @song.update(params[:song])
    redirect "/songs/#{params[:id]}"
  end
```

Be aware that this only works if we're using Rack::MethodOverRide in our config.ru file. 


