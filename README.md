# Analysis of Stock Market Data with Fourier Transform

## Overview

This repository contains a mathematical analysis project (Math 298) that applies Fourier Transform techniques to analyze stock market data. The project demonstrates how signal processing methods can be used to extract meaningful patterns and frequencies from financial time series data.

## Project Description

The analysis focuses on applying Fast Fourier Transform (FFT) to stock market data to:
- Identify periodic patterns and cycles in stock prices
- Analyze frequency domain characteristics of financial data
- Reconstruct signals using inverse FFT
- Study the spectral properties of stock market movements

### Primary Dataset
- **Stock**: GLD (SPDR Gold Shares)
- **Time Period**: October 27, 2023 to January 31, 2024
- **Frequency**: Hourly data
- **Data Source**: Yahoo Finance (via yfinance library)

## Files Structure

- `Extension_of_Final_298_stocks.ipynb` - Main Jupyter notebook containing the analysis
- `298___Analysis_of_Stock_Data_with_Fourier_Transform.pdf` - Project documentation/report
- `README.md` - This file

## Technical Approach

### Fourier Transform Analysis
1. **Data Preprocessing**: Extract closing prices from hourly stock data
2. **FFT Implementation**: Apply Fast Fourier Transform to price data
3. **Frequency Analysis**: Analyze amplitude spectrum and identify dominant frequencies
4. **Nyquist Frequency Consideration**: Limit analysis to frequencies below the Nyquist frequency to avoid aliasing
5. **Signal Reconstruction**: Use inverse FFT to reconstruct signals from frequency domain

### Key Mathematical Concepts
- Fast Fourier Transform (FFT)
- Inverse Fast Fourier Transform (IFFT)
- Nyquist-Shannon Sampling Theorem
- Frequency domain analysis
- Signal reconstruction and filtering
- Hodrick-Prescott filtering for trend extraction
- GARCH modeling for volatility analysis
- Power Spectral Density (PSD) computation
- Cross-validation techniques for parameter optimization

## Dependencies

The project requires the following Python libraries:

```
yfinance
numpy
pandas
matplotlib
scipy
seaborn
pyarrow
datetime
statsmodels  # For HP filtering
arch         # For GARCH modeling
```

## Installation

1. Clone this repository:
```bash
git clone https://github.com/adamsmohib/math-298-analysis-of-stock-market-data-with-fourier-transform.git
cd math-298-analysis-of-stock-market-data-with-fourier-transform
```

2. Install required dependencies:
```bash
pip install yfinance numpy pandas matplotlib scipy seaborn pyarrow statsmodels arch
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook Extension_of_Final_298_stocks.ipynb
```

## Usage

1. Open the Jupyter notebook `Extension_of_Final_298_stocks.ipynb`
2. Run the cells sequentially to:
   - Import required libraries
   - Fetch GLD stock data from Yahoo Finance
   - Perform FFT analysis on the price data
   - Visualize frequency domain characteristics
   - Reconstruct signals using inverse FFT
   - Compare original and reconstructed signals
   - Apply Hodrick-Prescott filtering with cross-validation
   - **Extended Analysis**: Implement GARCH modeling for volatility analysis
   - **Extended Analysis**: Analyze Power Spectral Density patterns
   - **Extended Analysis**: Explore additional financial instruments

## Key Results

The comprehensive analysis reveals:

### Initial Research (Core Paper)
- Frequency spectrum of GLD stock price movements
- Dominant frequencies in the hourly price data
- Signal reconstruction capabilities using FFT/IFFT
- Comparison between original and reconstructed price signals
- Implementation of Hodrick-Prescott filtering with cross-validation

### Extended Analysis (Post-Paper)
- **Power Spectral Density (PSD)**: Enhanced frequency domain analysis for deeper signal characterization
- **GARCH Modeling**: Volatility forecasting and risk analysis using econometric techniques
- **Cross-Validation Framework**: Systematic parameter optimization approaches

### Additional Analysis
- Extended exploration with alternative datasets (soybean commodity data)
- Power Spectral Density (PSD) analysis for enhanced frequency domain insights (implemented after initial paper completion)
- Demonstration of methodology applicability beyond equity markets

## Mathematical Framework

### Sampling Parameters
- **Sampling Rate (sr)**: 1 sample per hour
- **Nyquist Frequency**: 0.5 cycles per hour
- **Total Samples (N)**: Length of price data array
- **Period (T)**: N/sr hours

### Frequency Domain Analysis
The project implements:
```python
fourier_transform = fft(prices)
frequencies = np.linspace(0, nyquist_frequency, N // 2)
```

### Signal Reconstruction
```python
inverse_fourier_transform = ifft(fourier_transform_full)
```

### HP Filtering with Cross-Validation
```python
from statsmodels.tsa.filters.hp_filter import hpfilter
hp_cycle, trend = hpfilter(data, lamb=lambda_val)
```

### GARCH Volatility Modeling
```python
from arch import arch_model
model = arch_model(returns, vol='Garch', p=1, q=1)
garch_fit = model.fit()
```

## Educational Objectives

This project demonstrates:
1. Application of Fourier analysis to real-world financial data
2. Understanding of sampling theory and Nyquist limitations
3. Signal processing techniques in quantitative finance
4. Visualization of frequency domain characteristics
5. Practical implementation of FFT algorithms
6. Advanced time series decomposition using HP filtering
7. Volatility modeling and forecasting with GARCH
8. Cross-validation techniques for financial parameter optimization

## Future Extensions

Potential areas for further research:
- Analysis of multiple stock symbols simultaneously
- Comparison of different time periods and market conditions
- Implementation of advanced filtering techniques (Kalman, Butterworth)
- Wavelet analysis for time-frequency domain study
- Application to cryptocurrency or forex data
- Real-time signal processing and trading strategy development
- Machine learning integration with spectral features
- Risk management applications using volatility forecasting

## Course Information

- **Course**: Math 298 - Independent Research in Mathematics
- **Focus**: Mathematical Finance
- **Institution**: Diablo Valley College
- **Academic Period**: Spring 2024

## License

This project is available under the MIT License. See LICENSE file for more details.

## Author

**Adam Mohib** - [GitHub Profile](https://github.com/adamsmohib)

## Acknowledgments

- Course instructor
- Yahoo Finance for providing stock market data
- NumPy and SciPy communities for excellent scientific computing tools
