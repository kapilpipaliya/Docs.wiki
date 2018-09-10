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