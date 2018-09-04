Setting `    has_many(:jobs, Sce.Sales.Job, on_replace: :nilify)`

nilify when we dont pass any value to the `job` when updating on `job_sale` resolver.