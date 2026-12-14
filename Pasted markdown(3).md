Here is the complete project prompt covering everything discussed in this conversation. Copy this entire thing and use it anywhere.

---

# Dental X-Ray Imaging & Analysis Software — Complete Project Prompt

## Project Overview

Build a complete dental X-ray imaging and analysis desktop software for Windows. The software captures X-ray images from a sensor device, enhances them, detects dental issues using AI, manages patient records, and exports reports. This is software only — no firmware or hardware development included.

---

## Tech Stack

| Layer Technology    |                                  |
| ------------------- | -------------------------------- |
| Desktop App         | C# WPF .NET 8                    |
| IDE                 | Visual Studio 2022 Community     |
| Image Processing    | Python 3.11 + OpenCV             |
| AI Model            | PyTorch — train, export to ONNX  |
| AI Inference in App | Microsoft.ML.OnnxRuntime in C#   |
| Database Local      | SQLite via Microsoft.Data.Sqlite |
| Database Scale      | PostgreSQL                       |
| PDF Export          | QuestPDF                         |
| DICOM Export        | fo-dicom                         |
| Python Bridge       | Flask REST API on localhost:5000 |
| Web Dashboard       | React + Node.js (Phase 4)        |
| Version Control     | Git + GitHub                     |

---

## Team Structure

| Role Responsibility       |                                                       |
| ------------------------- | ----------------------------------------------------- |
| Lead                      | Architecture, decisions, integration, task assignment |
| C# .NET Developer         | WPF desktop app, UI, database, ONNX inference         |
| Python Developer          | AI model training, OpenCV scripts, ONNX export        |
| Node.js + React Developer | Web dashboard, REST API, patient reports online       |
| Embedded Engineer         | STM32 firmware, USB CDC communication                 |
| Hardware Developer        | PCB design, sensor module, enclosure                  |

---

## Project Folder Structure

```
DentalXray/
├── DentalXray.sln
├── DentalXray/                          -- C# WPF project
│   ├── App.xaml
│   ├── App.xaml.cs
│   ├── MainWindow.xaml
│   ├── MainWindow.xaml.cs
│   ├── DatabaseHelper.cs
│   ├── Models/
│   │   └── Patient.cs
│   ├── Views/
│   │   ├── PatientListWindow.xaml
│   │   ├── PatientListWindow.xaml.cs
│   │   ├── ExportWindow.xaml
│   │   └── ExportWindow.xaml.cs
│   ├── Services/
│   │   ├── ImageEnhancementService.cs
│   │   ├── AIDetectionService.cs
│   │   ├── ExportService.cs
│   │   └── USBService.cs
│   └── Assets/
│       └── sample_xray.jpg
├── PythonAI/                            -- Python project
│   ├── app.py                           -- Flask API
│   ├── enhance.py                       -- OpenCV enhancement
│   ├── train_model.py                   -- PyTorch training
│   ├── export_onnx.py                   -- Export to ONNX
│   ├── models/
│   │   └── dental_model.onnx
│   └── datasets/
│       └── dental_xray_dataset/
└── WebDashboard/                        -- Node.js + React
    ├── backend/
    │   ├── server.js
    │   ├── routes/
    │   │   ├── patients.js
    │   │   └── images.js
    │   └── db.js
    └── frontend/
        ├── src/
        │   ├── App.js
        │   ├── pages/
        │   │   ├── Dashboard.js
        │   │   ├── Patients.js
        │   │   └── Reports.js
        │   └── components/
        │       ├── PatientCard.js
        │       └── ImageViewer.js
        └── package.json

```

---

## Database Schema

```
CREATE TABLE Patients (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    Name TEXT NOT NULL,
    Age TEXT,
    Phone TEXT,
    Notes TEXT,
    ImagePath TEXT,
    EnhancedImagePath TEXT,
    AIResultPath TEXT,
    Date TEXT
);

CREATE TABLE Images (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    PatientId INTEGER,
    FilePath TEXT,
    Type TEXT,
    Date TEXT,
    FOREIGN KEY (PatientId) REFERENCES Patients(Id)
);

CREATE TABLE AIResults (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    PatientId INTEGER,
    ImageId INTEGER,
    DetectedIssues TEXT,
    Confidence REAL,
    Date TEXT,
    FOREIGN KEY (PatientId) REFERENCES Patients(Id)
);

```

---

## Phase 1 — Core Desktop App

### What To Build

- WPF app with dark theme UI
- Load and display X-ray images
- Patient information form
- SQLite database integration
- Save and retrieve patient records
- Patient list with click to load

### NuGet Packages To Install

| Package Purpose          |                    |
| ------------------------ | ------------------ |
| Microsoft.Data.Sqlite    | SQLite database    |
| Microsoft.ML.OnnxRuntime | AI inference later |
| fo-dicom                 | DICOM export later |
| QuestPDF                 | PDF export later   |

### MainWindow\.xaml — Full UI Code

```
<Window x:Class="DentalXray.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="Dental X-Ray System" Height="700" Width="1100"
        Background="#1e1e1e">

    <Grid Margin="20">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <TextBlock Grid.Row="0"
                   Text="Dental X-Ray Imaging System"
                   FontSize="22" FontWeight="Bold"
                   Foreground="White" Margin="0,0,0,20"/>

        <StackPanel Grid.Row="1" Orientation="Horizontal" Margin="0,0,0,15">
            <Button x:Name="btnLoad" Content="Load Image"
                    Width="140" Height="40" Margin="0,0,10,0"
                    Background="#0078d4" Foreground="White"
                    BorderThickness="0" Click="btnLoad_Click"/>
            <Button x:Name="btnEnhance" Content="Enhance"
                    Width="140" Height="40" Margin="0,0,10,0"
                    Background="#107c10" Foreground="White"
                    BorderThickness="0" Click="btnEnhance_Click"/>
            <Button x:Name="btnDetect" Content="AI Detect"
                    Width="140" Height="40" Margin="0,0,10,0"
                    Background="#ff8c00" Foreground="White"
                    BorderThickness="0" Click="btnDetect_Click"/>
            <Button x:Name="btnSave" Content="Save Patient"
                    Width="140" Height="40" Margin="0,0,10,0"
                    Background="#5c2d91" Foreground="White"
                    BorderThickness="0" Click="btnSave_Click"/>
            <Button x:Name="btnExport" Content="Export PDF"
                    Width="140" Height="40" Margin="0,0,10,0"
                    Background="#004b50" Foreground="White"
                    BorderThickness="0" Click="btnExport_Click"/>
            <Button x:Name="btnClear" Content="Clear"
                    Width="140" Height="40"
                    Background="#d13438" Foreground="White"
                    BorderThickness="0" Click="btnClear_Click"/>
        </StackPanel>

        <Grid Grid.Row="2">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="2*"/>
                <ColumnDefinition Width="20"/>
                <ColumnDefinition Width="1*"/>
            </Grid.ColumnDefinitions>

            <Border Grid.Column="0" Background="#2d2d2d" CornerRadius="8">
                <Image x:Name="imgDisplay"
                       Stretch="Uniform"
                       HorizontalAlignment="Center"
                       VerticalAlignment="Center"
                       Margin="10"/>
            </Border>

            <Border Grid.Column="2" Background="#2d2d2d"
                    CornerRadius="8" Padding="15">
                <StackPanel>
                    <TextBlock Text="Patient Information"
                               FontSize="16" FontWeight="Bold"
                               Foreground="White" Margin="0,0,0,15"/>

                    <TextBlock Text="Patient Name" Foreground="#888" Margin="0,0,0,5"/>
                    <TextBox x:Name="txtName" Height="35" Margin="0,0,0,15"
                             Padding="8,5" Background="#3d3d3d"
                             Foreground="White" BorderThickness="0"/>

                    <TextBlock Text="Age" Foreground="#888" Margin="0,0,0,5"/>
                    <TextBox x:Name="txtAge" Height="35" Margin="0,0,0,15"
                             Padding="8,5" Background="#3d3d3d"
                             Foreground="White" BorderThickness="0"/>

                    <TextBlock Text="Phone" Foreground="#888" Margin="0,0,0,5"/>
                    <TextBox x:Name="txtPhone" Height="35" Margin="0,0,0,15"
                             Padding="8,5" Background="#3d3d3d"
                             Foreground="White" BorderThickness="0"/>

                    <TextBlock Text="Notes" Foreground="#888" Margin="0,0,0,5"/>
                    <TextBox x:Name="txtNotes" Height="80" Margin="0,0,0,15"
                             Padding="8,5" Background="#3d3d3d"
                             Foreground="White" BorderThickness="0"
                             TextWrapping="Wrap" AcceptsReturn="True"/>

                    <TextBlock Text="AI Detection Result"
                               Foreground="#888" Margin="0,0,0,5"/>
                    <TextBox x:Name="txtAIResult" Height="60"
                             Padding="8,5" Background="#3d3d3d"
                             Foreground="#00ff88" BorderThickness="0"
                             TextWrapping="Wrap" IsReadOnly="True"/>

                    <TextBlock Text="Saved Patients"
                               FontSize="14" FontWeight="Bold"
                               Foreground="White" Margin="0,15,0,10"/>

                    <ListBox x:Name="lstPatients"
                             Background="#3d3d3d"
                             Foreground="White"
                             BorderThickness="0"
                             Height="150"
                             SelectionChanged="lstPatients_SelectionChanged"/>
                </StackPanel>
            </Border>
        </Grid>

        <Border Grid.Row="3" Background="#2d2d2d"
                CornerRadius="4" Padding="10,6" Margin="0,10,0,0">
            <TextBlock x:Name="txtStatus"
                       Text="Ready — Load an X-ray image to begin"
                       Foreground="#888" FontSize="12"/>
        </Border>
    </Grid>
</Window>

```

### MainWindow\.xaml.cs — Full Logic Code

```
using Microsoft.Win32;
using System;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media.Imaging;

namespace DentalXray
{
    public partial class MainWindow : Window
    {
        private string currentImagePath = "";
        private DatabaseHelper db = new DatabaseHelper();

        public MainWindow()
        {
            InitializeComponent();
            LoadPatientList();
        }

        private void LoadPatientList()
        {
            lstPatients.Items.Clear();
            var patients = db.GetAllPatients();
            foreach (var p in patients)
            {
                lstPatients.Items.Add($"{p.Id} | {p.Name} | {p.Age} | {p.Date}");
            }
        }

        private void btnLoad_Click(object sender, RoutedEventArgs e)
        {
            OpenFileDialog dlg = new OpenFileDialog();
            dlg.Filter = "Image Files|*.jpg;*.jpeg;*.png;*.bmp";
            if (dlg.ShowDialog() == true)
            {
                currentImagePath = dlg.FileName;
                imgDisplay.Source = new BitmapImage(new Uri(currentImagePath));
                txtStatus.Text = "Image loaded: " + currentImagePath;
            }
        }

        private void btnEnhance_Click(object sender, RoutedEventArgs e)
        {
            if (currentImagePath == "")
            {
                MessageBox.Show("Please load an image first.");
                return;
            }
            txtStatus.Text = "Enhancement coming in Phase 2";
            MessageBox.Show("Python OpenCV enhancement will be added in Phase 2.");
        }

        private void btnDetect_Click(object sender, RoutedEventArgs e)
        {
            if (currentImagePath == "")
            {
                MessageBox.Show("Please load an image first.");
                return;
            }
            txtStatus.Text = "AI detection coming in Phase 3";
            MessageBox.Show("AI caries detection will be added in Phase 3.");
        }

        private void btnSave_Click(object sender, RoutedEventArgs e)
        {
            if (txtName.Text.Trim() == "")
            {
                MessageBox.Show("Please enter patient name.");
                return;
            }

            var patient = new Patient
            {
                Name = txtName.Text.Trim(),
                Age = txtAge.Text.Trim(),
                Phone = txtPhone.Text.Trim(),
                Notes = txtNotes.Text.Trim(),
                ImagePath = currentImagePath
            };

            db.SavePatient(patient);
            LoadPatientList();
            txtStatus.Text = "Patient saved: " + patient.Name;
            MessageBox.Show("Patient saved successfully.");
        }

        private void btnExport_Click(object sender, RoutedEventArgs e)
        {
            txtStatus.Text = "PDF export coming in Phase 4";
            MessageBox.Show("PDF and DICOM export will be added in Phase 4.");
        }

        private void btnClear_Click(object sender, RoutedEventArgs e)
        {
            imgDisplay.Source = null;
            txtName.Text = "";
            txtAge.Text = "";
            txtPhone.Text = "";
            txtNotes.Text = "";
            txtAIResult.Text = "";
            currentImagePath = "";
            txtStatus.Text = "Cleared — Ready for next patient";
        }

        private void lstPatients_SelectionChanged(object sender, SelectionChangedEventArgs e)
        {
            if (lstPatients.SelectedItem == null) return;

            string selected = lstPatients.SelectedItem.ToString();
            string idStr = selected.Split('|')[0].Trim();

            if (int.TryParse(idStr, out int id))
            {
                var patients = db.GetAllPatients();
                var patient = patients.Find(p => p.Id == id);

                if (patient != null)
                {
                    txtName.Text = patient.Name;
                    txtAge.Text = patient.Age;
                    txtPhone.Text = patient.Phone;
                    txtNotes.Text = patient.Notes;

                    if (!string.IsNullOrEmpty(patient.ImagePath))
                    {
                        try
                        {
                            imgDisplay.Source = new BitmapImage(new Uri(patient.ImagePath));
                        }
                        catch
                        {
                            txtStatus.Text = "Image file not found for this patient";
                        }
                    }

                    txtStatus.Text = "Loaded patient: " + patient.Name;
                }
            }
        }
    }
}

```

### DatabaseHelper.cs — Full Code

```
using Microsoft.Data.Sqlite;
using System;
using System.Collections.Generic;
using System.IO;

namespace DentalXray
{
    public class Patient
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public string Age { get; set; }
        public string Phone { get; set; }
        public string Notes { get; set; }
        public string ImagePath { get; set; }
        public string Date { get; set; }
    }

    public class DatabaseHelper
    {
        private string dbPath = Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.Desktop),
            "DentalXray.db"
        );

        private string ConnectionString => $"Data Source={dbPath}";

        public DatabaseHelper()
        {
            CreateDatabase();
        }

        private void CreateDatabase()
        {
            using var conn = new SqliteConnection(ConnectionString);
            conn.Open();

            string sql = @"CREATE TABLE IF NOT EXISTS Patients (
                Id INTEGER PRIMARY KEY AUTOINCREMENT,
                Name TEXT NOT NULL,
                Age TEXT,
                Phone TEXT,
                Notes TEXT,
                ImagePath TEXT,
                Date TEXT
            )";

            using var cmd = new SqliteCommand(sql, conn);
            cmd.ExecuteNonQuery();
        }

        public void SavePatient(Patient patient)
        {
            using var conn = new SqliteConnection(ConnectionString);
            conn.Open();

            string sql = @"INSERT INTO Patients
                (Name, Age, Phone, Notes, ImagePath, Date)
                VALUES
                (@Name, @Age, @Phone, @Notes, @ImagePath, @Date)";

            using var cmd = new SqliteCommand(sql, conn);
            cmd.Parameters.AddWithValue("@Name", patient.Name);
            cmd.Parameters.AddWithValue("@Age", patient.Age ?? "");
            cmd.Parameters.AddWithValue("@Phone", patient.Phone ?? "");
            cmd.Parameters.AddWithValue("@Notes", patient.Notes ?? "");
            cmd.Parameters.AddWithValue("@ImagePath", patient.ImagePath ?? "");
            cmd.Parameters.AddWithValue("@Date", DateTime.Now.ToString("yyyy-MM-dd HH:mm:ss"));
            cmd.ExecuteNonQuery();
        }

        public List<Patient> GetAllPatients()
        {
            var patients = new List<Patient>();

            using var conn = new SqliteConnection(ConnectionString);
            conn.Open();

            string sql = "SELECT * FROM Patients ORDER BY Id DESC";
            using var cmd = new SqliteCommand(sql, conn);
            using var reader = cmd.ExecuteReader();

            while (reader.Read())
            {
                patients.Add(new Patient
                {
                    Id = reader.GetInt32(0),
                    Name = reader.GetString(1),
                    Age = reader.GetString(2),
                    Phone = reader.GetString(3),
                    Notes = reader.GetString(4),
                    ImagePath = reader.GetString(5),
                    Date = reader.GetString(6)
                });
            }

            return patients;
        }

        public void DeletePatient(int id)
        {
            using var conn = new SqliteConnection(ConnectionString);
            conn.Open();

            string sql = "DELETE FROM Patients WHERE Id = @Id";
            using var cmd = new SqliteCommand(sql, conn);
            cmd.Parameters.AddWithValue("@Id", id);
            cmd.ExecuteNonQuery();
        }
    }
}

```

---

## Phase 2 — Image Enhancement

### Python Setup

Install libraries:

```
pip install opencv-python numpy flask pillow torch torchvision

```

### app.py — Flask API

```
from flask import Flask, request, jsonify
import cv2
import numpy as np
import os

app = Flask(__name__)

@app.route('/enhance', methods=['POST'])
def enhance():
    file = request.files['image']
    img = cv2.imdecode(np.frombuffer(file.read(), np.uint8), cv2.IMREAD_GRAYSCALE)
    enhanced = cv2.equalizeHist(img)
    clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8,8))
    enhanced = clahe.apply(enhanced)
    output_path = "enhanced_output.jpg"
    cv2.imwrite(output_path, enhanced)
    return jsonify({"status": "done", "output": output_path})

@app.route('/detect', methods=['POST'])
def detect():
    return jsonify({"status": "AI detection coming in Phase 3"})

if __name__ == '__main__':
    app.run(port=5000, debug=True)

```

### ImageEnhancementService.cs — Call Python From C\#

```
using System.Net.Http;
using System.Threading.Tasks;
using System.IO;

namespace DentalXray.Services
{
    public class ImageEnhancementService
    {
        private HttpClient client = new HttpClient();

        public async Task<string> EnhanceImage(string imagePath)
        {
            var form = new MultipartFormDataContent();
            var imageBytes = File.ReadAllBytes(imagePath);
            form.Add(new ByteArrayContent(imageBytes), "image", "input.jpg");

            var response = await client.PostAsync("http://localhost:5000/enhance", form);
            var result = await response.Content.ReadAsStringAsync();
            return result;
        }
    }
}

```

---

## Phase 3 — AI Detection

### train\_model.py — PyTorch Training

```
import torch
import torch.nn as nn
import torchvision
import torchvision.transforms as transforms
from torch.utils.data import DataLoader

# Define simple CNN model
class DentalCNN(nn.Module):
    def __init__(self):
        super(DentalCNN, self).__init__()
        self.conv1 = nn.Conv2d(1, 32, 3, padding=1)
        self.conv2 = nn.Conv2d(32, 64, 3, padding=1)
        self.pool = nn.MaxPool2d(2, 2)
        self.fc1 = nn.Linear(64 * 56 * 56, 512)
        self.fc2 = nn.Linear(512, 2)
        self.relu = nn.ReLU()

    def forward(self, x):
        x = self.pool(self.relu(self.conv1(x)))
        x = self.pool(self.relu(self.conv2(x)))
        x = x.view(-1, 64 * 56 * 56)
        x = self.relu(self.fc1(x))
        x = self.fc2(x)
        return x

model = DentalCNN()
print("Model created successfully")

```

### export\_onnx.py — Export Model

```
import torch
from train_model import DentalCNN

model = DentalCNN()
model.eval()

dummy_input = torch.randn(1, 1, 224, 224)

torch.onnx.export(
    model,
    dummy_input,
    "models/dental_model.onnx",
    input_names=["input"],
    output_names=["output"],
    opset_version=11
)

print("Model exported to ONNX successfully")

```

### AIDetectionService.cs — Run ONNX In C\#

```
using Microsoft.ML.OnnxRuntime;
using Microsoft.ML.OnnxRuntime.Tensors;
using System;
using System.Linq;

namespace DentalXray.Services
{
    public class AIDetectionService
    {
        private InferenceSession session;

        public AIDetectionService(string modelPath)
        {
            session = new InferenceSession(modelPath);
        }

        public string DetectIssues(float[] imageData)
        {
            var tensor = new DenseTensor<float>(imageData, new[] { 1, 1, 224, 224 });
            var inputs = new[] { NamedOnnxValue.CreateFromTensor("input", tensor) };

            using var results = session.Run(inputs);
            var output = results.First().AsEnumerable<float>().ToArray();

            int predicted = output[0] > output[1] ? 0 : 1;
            return predicted == 1 ? "Caries detected — please review highlighted areas"
                                  : "No issues detected";
        }
    }
}

```

---

## Phase 4 — Export

### ExportService.cs — PDF Export

```
using QuestPDF.Fluent;
using QuestPDF.Helpers;
using QuestPDF.Infrastructure;

namespace DentalXray.Services
{
    public class ExportService
    {
        public void ExportPatientPDF(Patient patient, string outputPath)
        {
            QuestPDF.Settings.License = LicenseType.Community;

            Document.Create(container =>
            {
                container.Page(page =>
                {
                    page.Size(PageSizes.A4);
                    page.Margin(2, Unit.Centimetre);

                    page.Content().Column(col =>
                    {
                        col.Item().Text("Dental X-Ray Report")
                           .FontSize(24).Bold();

                        col.Item().Text($"Patient: {patient.Name}");
                        col.Item().Text($"Age: {patient.Age}");
                        col.Item().Text($"Phone: {patient.Phone}");
                        col.Item().Text($"Date: {patient.Date}");
                        col.Item().Text($"Notes: {patient.Notes}");
                    });
                });
            }).GeneratePdf(outputPath);
        }
    }
}

```

---

## Phase 4 — Web Dashboard

### Node.js Backend — server.js

```
const express = require('express')
const cors = require('cors')
const app = express()

app.use(cors())
app.use(express.json())

const patientsRouter = require('./routes/patients')
app.use('/api/patients', patientsRouter)

app.listen(3001, () => {
    console.log('Server running on port 3001')
})

```

### patients.js Route

```
const express = require('express')
const router = express.Router()
const Database = require('better-sqlite3')
const db = new Database('DentalXray.db')

router.get('/', (req, res) => {
    const patients = db.prepare('SELECT * FROM Patients ORDER BY Id DESC').all()
    res.json(patients)
})

router.get('/:id', (req, res) => {
    const patient = db.prepare('SELECT * FROM Patients WHERE Id = ?').get(req.params.id)
    res.json(patient)
})

module.exports = router

```

### React Dashboard — App.js

```
import React, { useState, useEffect } from 'react'

function App() {
    const [patients, setPatients] = useState([])

    useEffect(() => {
        fetch('http://localhost:3001/api/patients')
            .then(res => res.json())
            .then(data => setPatients(data))
    }, [])

    return (
        <div style={{ padding: 20, background: '#1e1e1e', minHeight: '100vh', color: 'white' }}>
            <h1>Dental X-Ray Dashboard</h1>
            <table style={{ width: '100%', borderCollapse: 'collapse' }}>
                <thead>
                    <tr style={{ background: '#2d2d2d' }}>
                        <th style={{ padding: 10 }}>ID</th>
                        <th style={{ padding: 10 }}>Name</th>
                        <th style={{ padding: 10 }}>Age</th>
                        <th style={{ padding: 10 }}>Phone</th>
                        <th style={{ padding: 10 }}>Date</th>
                    </tr>
                </thead>
                <tbody>
                    {patients.map(p => (
                        <tr key={p.Id} style={{ borderBottom: '1px solid #3d3d3d' }}>
                            <td style={{ padding: 10 }}>{p.Id}</td>
                            <td style={{ padding: 10 }}>{p.Name}</td>
                            <td style={{ padding: 10 }}>{p.Age}</td>
                            <td style={{ padding: 10 }}>{p.Phone}</td>
                            <td style={{ padding: 10 }}>{p.Date}</td>
                        </tr>
                    ))}
                </tbody>
            </table>
        </div>
    )
}

export default App

```

---

## Build Order Summary

| Phase What Gets Built Who  |                                                    |                     |
| -------------------------- | -------------------------------------------------- | ------------------- |
| Phase 1                    | WPF app, UI, SQLite database, patient management   | C# Dev              |
| Phase 1                    | Dental dataset research, PyTorch environment setup | Python Dev          |
| Phase 1                    | Web dashboard wireframes, Node.js project setup    | Node.js + React Dev |
| Phase 2                    | OpenCV enhancement Python script, Flask API        | Python Dev          |
| Phase 2                    | C# connects to Flask, shows enhanced image         | C# Dev              |
| Phase 3                    | Train caries detection model, export to ONNX       | Python Dev          |
| Phase 3                    | Load ONNX in C#, show AI results in UI             | C# Dev              |
| Phase 4                    | PDF export with QuestPDF, DICOM with fo-dicom      | C# Dev              |
| Phase 4                    | Node.js REST API, React web dashboard              | Node.js + React Dev |
| Phase 4                    | Full system integration and testing                | All team            |

---

## NuGet Packages — C# Project

```
Microsoft.Data.Sqlite
Microsoft.ML.OnnxRuntime
fo-dicom
QuestPDF

```

## Python Libraries

```
pip install opencv-python numpy flask torch torchvision pillow

```

## Node.js Packages

```
npm install express cors better-sqlite3

```

## React Packages

```
npx create-react-app dashboard
npm install axios react-router-dom

```

---

## Key Decisions Already Made

| Decision Choice Reason  |                    |                                  |
| ----------------------- | ------------------ | -------------------------------- |
| Desktop framework       | C# WPF .NET 8      | Best for Windows hardware access |
| AI bridge               | ONNX Runtime in C# | No Python needed in production   |
| Development bridge      | Flask REST API     | Simple for development phase     |
| Database local          | SQLite             | Zero setup, works offline        |
| Database scale          | PostgreSQL         | Multi-clinic support later       |
| PDF export              | QuestPDF           | Simpler than iTextSharp          |
| DICOM export            | fo-dicom           | Industry standard for medical    |
| Web backend             | Node.js Express    | Your team already knows it       |
| Web frontend            | React              | Your team already knows it       |