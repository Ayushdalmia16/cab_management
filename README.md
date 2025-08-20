# Cab Booking Management System

This is a C++ console-based Cab Booking Management System. It allows users to sign up, log in, book cabs between different areas, and manage both user and cab driver records. The system uses text files for persistent storage.

## Features

- **User Management**
  - Sign up and log in
  - View and modify user details
  - Book cabs between predefined areas
  - Provide feedback and access helpdesk

- **Cab Driver Management**
  - Add new cab driver records
  - View, search, and modify cab driver details

- **Cab Booking**
  - Book cabs of different types (Micro, Mini, Sedan, Luxury)
  - Calculates shortest path and fare between areas using Dijkstra's and Floyd-Warshall algorithms

- **Feedback and Helpdesk**
  - Submit feedback and suggestions
  - Access helpdesk for complaints and technical issues

## File Structure

- [`cbs2finalproject.cpp`](cbs2finalproject.cpp): Main source code for the system
- [`userRecord.txt`](userRecord.txt): Stores user records
- [`cabdriverRecord.txt`](cabdriverRecord.txt): Stores cab driver records
- [`price.txt`](price.txt): Stores cab driver price information
- [`record.txt`](record.txt): Temporary file for record modifications

## How to Run

1. Open the project in your C++ IDE (e.g., Visual Studio Code).
2. Make sure you have a C++17 compatible compiler.
3. Compile the code:
   ```sh
   g++ -std=c++17 cbs2finalproject.cpp -o cabbooking
   ```
4. Run the executable:
   ```sh
   ./cabbooking
   ```
5. Follow the on-screen instructions to use the system.

## Dependencies

- This project requires a C++17 compatible compiler.
- No external libraries are required.

## Notes

- Ensure that the data files (`userRecord.txt`, `cabdriverRecord.txt`, `price.txt`, `record.txt`) are in the same directory as the executable.
- For any issues or feedback, please contact the developer.

## Developer

- **Name**: Your Name
- **Email**: your.email@example.com
- **GitHub**: [YourGitHubProfile](https://github.com/YourGitHubProfile)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

