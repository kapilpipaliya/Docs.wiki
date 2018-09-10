### cbrewster: How do you pass things into dataloader?
eli
```
  def context(ctx) do
    default_params = Map.take(ctx, [:current_user])
    loader =
      Dataloader.new
      |> Dataloader.add_source(Assets, Assets.data(default_params))

    Map.put(ctx, :loader, loader)
  end
```
wackyzacck: [look at the end of this](https://github.com/absinthe-graphql/absinthe/issues/443#issuecomment-405929499)\
eli7:
```
defmodule Assets
  def data(args) do
    Dataloader.Ecto.new(DB.Repo, [
      query: &query/2,
      default_params: args,
    ])
  end

  def query(queryable, params) do
    #do your query or whatever auth here
  end
end
```
or in data whichever
cbrewster7:32 PM
Cool, thanks! :smile:
\
Sorry, I might be missing something simple. But how do you actually use the current_user once its assigned? (i.e. I might be Dataloading a Deal object and I need to adjust the query for authorization). Is that accessible from the query/2 function?
￼
eli
```
defmodule Assets
  def data(args) do
    Dataloader.Ecto.new(DB.Repo, [
      query: &query/2,
      default_params: args,
    ])
  end

  def query(queryable, params) do
    #do your query or whatever auth here
  end
end
```
or in data whichever
￼
cbrewster\
Okay that makes sense! Also is it suggested to always go through Dataloader to access anything from the database? Or just in the N+1 case in the schema?
￼
eli\
I don’t think you can pass in dataloader in a top level query (edited)
￼
dpehrson\
That is currently true.Root-level fields can’t use dataloader currently.
eg query { customers { ... } }
￼
eli\
I think use dataloader when you can is a good practice especially if you have your auth behind it
￼
cbrewster\
Okay :disappointed: not a big deal, was just hoping to be able to have all the authorization code in one place
￼
eli\
but that’s all theory from me as i haven’t built out a big gql thing yet
