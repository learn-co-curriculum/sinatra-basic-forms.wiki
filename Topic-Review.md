# Sinatra Basic Forms Topic Review

### Learning Objectives

1. Create `edit` and `update` actions in a Sinatra Application.
2. Use nested params to update our models. 
3. BONUS - use Method::OverRide to use the correct HTTP action for an update

### SETUP

Before the lab-review begins:

1. Run bundle install, `rake db:migrate`, `rake db:migrate SINATRA_ENV=test`, and `rake db:seed`. 
2. Create a file in the `view/songs` directory called `edit.erb`. Build out a shell of an html form.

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

3. Create routes in app.rb to handle rendering and submission of this form.

```ruby
  get '/songs/:id/edit' do
    @song = Song.find(params[:id])
    erb :'songs/edit'
  end

  post '/songs/:id' do

  end
```
