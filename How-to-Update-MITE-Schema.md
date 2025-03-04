This protocol describes the steps needed to update `mite_schema` and its dependent repositories.

This protocol assumes that schema changes have been discussed with and approved by the MITE Governing Body as described in [Governance](https://github.com/mite-standard/.github/blob/main/GOVERNANCE.md).

## `mite_schema`

- Check out a new branch
- Modify the schema in `mite_schema/schema/entry.json`
- Modify the example file in `tests/example_files/example_valid.json`
- Run the tests using `pytest`
- Bump version in `pyproject.toml`, describe changes in `CHANGELOG.md`
- Create a pull request, wait for CI/CD to pass, request review
- Merge branch into main, delete feature branch
- Create a new release -> pulled automatically to Zenodo and PyPI

## `mite_data`

- Check out a new branch
- Update `pyproject.toml` for new version of `mite_schema`, bump `mite_extras` version
- Update `mite_extras` for the changes to `mite_schema`, in particular the data classes that are affected by the changes
- Modify the example file in `tests/test_processing/example_indir_mite/example_valid.json`
- Adjust/add tests, run the tests using `pytest`
- Describe changes in `CHANGELOG.md`
- Create a pull request, wait for CI/CD to pass, request review
- Merge branch into main, delete feature branch
- Create a new release -> pulled automatically to Zenodo and PyPI

## `mite_data`

- Check out a new branch
- Update `pyproject.toml` for new version of `mite_schema` and `mite_extras`, bump `mite_data` version
- Modify the example file in `tests/test_processing/example_files/MITE000000_valid.json`
- Run the tests using `pytest`
- Update data files to adhere to the modified schema
- Describe changes in `CHANGELOG.md`
- Create a pull request, wait for CI/CD to pass, request review
- Merge branch into main, delete feature branch
- Create a new release -> pulled automatically to Zenodo 

## `mite_web`

- Check out a new branch
- Update `pyproject.toml` for new version of `mite_extras`, bump `mite_web` version
- Modify web app to adhere to new schema version, in particular
  - `mite_web/templates/active_reaction.html` and `mite_web/templates/active_table.html` if new parameters were added
  - `mite_web/templates/submission_form.html` and `mite_web/static/js/submission.js` to update the submission form to accept new parameters
- Describe changes in `CHANGELOG.md`
- Build docker-container locally 
- Create a pull request, request review
- Merge branch into main, delete feature branch
- Create a new release -> pulled automatically to Zenodo 

