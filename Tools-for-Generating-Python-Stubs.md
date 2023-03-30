## Static analysis
* [mypy's stubgen](https://mypy.readthedocs.io/en/stable/stubgen.html): `stubgen fiona` 
* [Microsoft's pyright](https://github.com/microsoft/pyright/blob/main/docs/type-stubs.md): `pyright --createstub fiona`
* [Google's pytype](https://google.github.io/pytype/): `pytype --always-use-return-annotations --no-report-errors fiona`
## Runtime analysis
* Instagram's MonkeyType: https://github.com/instagram/MonkeyType
* pyannotate by Guido van Rossum, latest release Sept. 2019 https://pypi.org/project/pyannotate/