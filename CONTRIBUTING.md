# Contributing

Thank you for helping improve Task Manager.

## Development setup

1. Fork the repository and create a feature branch.
2. Create a virtual environment and install dependencies:

   ```powershell
   py -m venv .venv
   .venv\Scripts\Activate.ps1
   python -m pip install -r requirements.txt
   ```

3. Run the app from its source directory:

   ```powershell
   cd "TASK MANAGER"
   python main.py
   ```

## Making changes

- Keep changes focused and preserve existing behavior unless the change is intentional.
- Use the existing Python and PyQt5 conventions.
- Do not commit credentials, API keys, generated cache files, or local runtime data.
- Test the relevant desktop workflow and any changed notification or voice integration.
- Update `README.md` when setup or public behavior changes.

## Submitting contributions

Open a pull request with:

- A concise description of the change
- The motivation and affected workflows
- Manual test steps and platform details
- Screenshots for visible UI changes when practical

By contributing, you agree that your contributions will be licensed under the repository's MIT License.
