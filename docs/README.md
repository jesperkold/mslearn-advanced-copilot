## How to Run the Project

This project is a FastAPI-based Travel Weather API that provides historical weather data for various countries and cities. Follow these steps to set up and run the application.

### Prerequisites
- Python 3.10 or later
- Virtual environment (recommended)
- Git (for cloning the repository)

### Installation
1. Clone the repository:
   ```sh
   git clone https://github.com/MicrosoftDocs/mslearn-advanced-copilot.git
   cd mslearn-advanced-copilot
   ```

2. Create and activate a virtual environment:
   ```sh
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```

### Running the Application
1. Start the FastAPI server using Uvicorn:
   ```sh
   uvicorn main:app --reload --host 0.0.0.0 --port 8000
   ```

2. Open your browser and navigate to `http://localhost:8000/docs` to access the interactive API documentation.

### Alternative: Using Dev Container
If using Visual Studio Code with Dev Containers:
1. Open the project in VS Code.
2. When prompted, reopen in the container.
3. The server will start automatically via the `postAttachCommand` in [`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json ".devcontainer/devcontainer.json").

### Testing
Run the tests with pytest:
```sh
pytest
```

### API Endpoints
- `GET /`: Redirects to API documentation.
- [`GET /countries`](main.py ): Lists all countries.
- [`GET /countries/{country}/cities`](main.py ): Lists cities in a country.
- [`GET /countries/{country}/{city}/{month}`](main.py ): Returns monthly average weather data.

For more details, refer to [`README.md`](README.md "README.md").