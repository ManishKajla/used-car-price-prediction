# Used Car Price Prediction

A machine learning web application that predicts the price of used cars based on various features using Streamlit for the web interface.

## Features

- **Interactive Web Interface**: Built with Streamlit for easy user interaction
- **Multiple Car Brands**: Supports prediction for various car manufacturers
- **Comprehensive Features**: Considers multiple factors including:
  - Car brand and model year
  - Kilometers driven
  - Fuel type (Diesel, Petrol, LPG, CNG)
  - Seller type (Individual, Dealer, Trustmark Dealer)
  - Transmission type (Manual, Automatic)
  - Owner history
  - Mileage, engine capacity, and max power
  - Number of seats

## Project Structure

```
├── app.py              # Main Streamlit application
├── model.pkl           # Trained machine learning model
├── Cardetails.csv      # Dataset used for training
├── Untitled.ipynb     # Jupyter notebook for data analysis and model training
├── .gitignore         # Git ignore file
└── README.md          # Project documentation
```

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd "Used car Price prediction"
   ```

2. Install required dependencies:
   ```bash
   pip install streamlit pandas numpy scikit-learn
   ```

## Usage

### Running the Web Application

To start the Streamlit web application:

```bash
streamlit run app.py
```

The application will open in your default web browser at `http://localhost:8501`.

### Using the Application

1. **Select Car Brand**: Choose from the available car brands in the dropdown
2. **Set Car Year**: Use the slider to select the manufacturing year (1994-2024)
3. **Kilometers Driven**: Specify how many kilometers the car has been driven
4. **Fuel Type**: Select the fuel type (Diesel, Petrol, LPG, CNG)
5. **Seller Type**: Choose between Individual, Dealer, or Trustmark Dealer
6. **Transmission**: Select Manual or Automatic transmission
7. **Owner History**: Specify the ownership history
8. **Vehicle Specifications**: Set mileage, engine capacity, max power, and number of seats
9. **Get Prediction**: Click the "Predict" button to get the estimated price

## Model Information

The application uses a pre-trained machine learning model (`model.pkl`) that has been trained on historical car sales data. The model considers multiple features to provide accurate price predictions.

### Supported Car Brands

The model supports the following car brands:
- Maruti, Skoda, Honda, Hyundai, Toyota, Ford, Renault, Mahindra
- Tata, Chevrolet, Datsun, Jeep, Mercedes-Benz, Mitsubishi, Audi
- Volkswagen, BMW, Nissan, Lexus, Jaguar, Land Rover, MG, Volvo
- Daewoo, Kia, Fiat, Force, Ambassador, Ashok, Isuzu, Opel

## Data Processing

The application automatically processes categorical data by converting:
- Car brands to numerical values (1-31)
- Owner types to numerical scale (1-5)
- Fuel types to numerical values (1-4)
- Seller types to numerical values (1-3)
- Transmission types to numerical values (1-2)

## Development

### Jupyter Notebook

The `Untitled.ipynb` file contains the data analysis and model training process. You can explore this notebook to understand:
- Data exploration and visualization
- Feature engineering
- Model training and evaluation
- Model selection process

### Dependencies

- `streamlit`: Web application framework
- `pandas`: Data manipulation and analysis
- `numpy`: Numerical computing
- `scikit-learn`: Machine learning library (for model training)

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- Dataset source: Car details from various sources
- Built with Streamlit for the web interface
- Machine learning model trained using scikit-learn

---

**Note**: This is a demonstration project for educational purposes. For production use, consider implementing additional features like model validation, error handling, and data validation.