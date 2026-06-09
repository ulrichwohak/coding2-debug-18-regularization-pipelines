# Solutions (instructor key)

`git diff main..solutions` shows every fix. Two defects were seeded into `main`.

## Bug 1 -- Software / wrong GridSearch parameter name (raises an error)

The Ridge grid uses `param_grid={"alpha": ...}`, but inside a pipeline the estimator step is
named `model`, so the key must be `model__alpha`:

```
ValueError: Invalid parameter 'alpha' for estimator Pipeline(...)
```

**Fix:** use `param_grid={"model__alpha": [...]}`.

## Bug 2 -- Analytic / scaling outside cross-validation (silent)

The numeric features are standardised on the **entire** dataset before tuning
(`X[numeric] = StandardScaler().fit_transform(X[numeric])`) and the pipeline only passes them
through. Each CV fold's scaling then depends on data in the validation fold -- a leak that
makes the cross-validated RMSE optimistic.

**Fix:** put `StandardScaler()` back inside the `ColumnTransformer`/pipeline (as in the
lecture) so scaling is refit within each fold, and do not pre-scale `X`.
