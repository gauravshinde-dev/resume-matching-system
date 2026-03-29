# Resume Matching System

A sophisticated AI-powered system that intelligently matches resumes with job descriptions using natural language processing and machine learning techniques.

## Overview

The Resume Matching System automates the candidate screening process by analyzing resumes against job requirements, calculating compatibility scores, and identifying the best-fit candidates for specific roles. This tool helps recruiters and hiring managers save time while improving the quality of candidate shortlisting.

## Features

### Core Functionality
- **Automated Resume Parsing**: Extract key information from resumes in multiple formats (PDF, DOCX, TXT)
- **Job Description Analysis**: Parse and understand job requirements, skills, and qualifications
- **Intelligent Matching Algorithm**: Calculate similarity scores based on:
  - Skills match
  - Experience level
  - Educational qualifications
  - Keywords and domain expertise
- **Ranking System**: Automatically rank candidates by relevance to the position
- **Detailed Match Reports**: Generate comprehensive reports showing match breakdown

### Advanced Features
- **Bulk Processing**: Process multiple resumes simultaneously
- **Customizable Weights**: Adjust importance of different criteria (skills, experience, education)
- **Skill Synonym Recognition**: Understand related skills (e.g., "JavaScript" ≈ "JS", "Machine Learning" ≈ "ML")
- **Experience Gap Analysis**: Identify missing skills or qualifications
- **Export Capabilities**: Export results to CSV, Excel, or JSON formats

## Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Virtual environment (recommended)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/resume-matching-system.git
   cd resume-matching-system
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Download required NLP models**
   ```bash
   python -m spacy download en_core_web_sm
   ```

5. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

## Usage

### Basic Usage

```python
from resume_matcher import ResumeMatcher

# Initialize the matcher
matcher = ResumeMatcher()

# Load job description
job_description = matcher.load_job_description("path/to/job_description.txt")

# Load resumes
resumes = matcher.load_resumes("path/to/resumes/")

# Match and rank
results = matcher.match_resumes(job_description, resumes)

# Display top candidates
for candidate in results[:5]:
    print(f"{candidate.name}: {candidate.score}%")
```

### Command Line Interface

```bash
# Match a single resume
python match.py --job job_desc.txt --resume candidate_resume.pdf

# Process multiple resumes
python match.py --job job_desc.txt --resumes ./resumes_folder/ --output results.csv

# Customize matching weights
python match.py --job job_desc.txt --resumes ./resumes/ --skill-weight 0.5 --exp-weight 0.3 --edu-weight 0.2
```

### Web Interface

```bash
# Start the web server
python app.py

# Access at http://localhost:5000
```

## Project Structure

```
resume-matching-system/
│
├── src/
│   ├── parser/
│   │   ├── resume_parser.py      # Resume extraction logic
│   │   └── job_parser.py         # Job description parsing
│   │
│   ├── matcher/
│   │   ├── similarity.py         # Matching algorithms
│   │   └── scorer.py             # Scoring system
│   │
│   ├── nlp/
│   │   ├── preprocessor.py       # Text preprocessing
│   │   └── skill_extractor.py    # Skill identification
│   │
│   └── utils/
│       ├── file_handler.py       # File I/O operations
│       └── config.py             # Configuration management
│
├── data/
│   ├── skills_database.json      # Skills taxonomy
│   └── synonyms.json             # Skill synonyms mapping
│
├── tests/
│   ├── test_parser.py
│   ├── test_matcher.py
│   └── test_nlp.py
│
├── web/
│   ├── app.py                    # Flask/FastAPI application
│   ├── templates/
│   └── static/
│
├── requirements.txt
├── .env.example
├── README.md
└── LICENSE
```

## Matching Algorithm

The system uses a multi-factor scoring approach:

1. **Skills Matching (40% default weight)**
   - Exact skill matches
   - Related skills (using synonyms)
   - Skill proficiency levels

2. **Experience Matching (35% default weight)**
   - Years of experience
   - Relevant industry experience
   - Role similarity

3. **Education Matching (15% default weight)**
   - Degree level match
   - Field of study relevance
   - Certifications

4. **Keyword Relevance (10% default weight)**
   - Domain-specific terminology
   - Job-specific requirements

**Final Score Calculation:**
```
Final Score = (Skills Score × 0.40) + 
              (Experience Score × 0.35) + 
              (Education Score × 0.15) + 
              (Keyword Score × 0.10)
```

## Configuration

Edit `config.yaml` to customize:

```yaml
matching:
  weights:
    skills: 0.40
    experience: 0.35
    education: 0.15
    keywords: 0.10
  
  thresholds:
    minimum_score: 60
    top_candidates: 10

parsing:
  supported_formats: [pdf, docx, txt]
  extract_photos: false
  
nlp:
  model: en_core_web_sm
  min_skill_confidence: 0.7
```

## API Reference

### ResumeMatcher Class

```python
class ResumeMatcher:
    def __init__(self, config_path=None)
    def load_job_description(self, file_path)
    def load_resumes(self, directory_path)
    def match_resumes(self, job_desc, resumes, top_n=10)
    def export_results(self, results, format='csv', output_path='results')
```

### MatchResult Object

```python
{
    'candidate_name': str,
    'overall_score': float,
    'skills_score': float,
    'experience_score': float,
    'education_score': float,
    'matched_skills': list,
    'missing_skills': list,
    'experience_years': int,
    'recommendations': str
}
```

## Dependencies

Core libraries:
- `spaCy` - Natural language processing
- `PyPDF2` / `pdfplumber` - PDF parsing
- `python-docx` - DOCX parsing
- `scikit-learn` - Machine learning algorithms
- `pandas` - Data manipulation
- `numpy` - Numerical operations
- `flask` / `fastapi` - Web framework (optional)

See `requirements.txt` for complete list.

## Testing

```bash
# Run all tests
pytest

# Run specific test suite
pytest tests/test_matcher.py

# Run with coverage
pytest --cov=src tests/
```

## Performance

- **Processing Speed**: ~2-3 resumes per second (depends on format and length)
- **Accuracy**: 85-90% skill extraction accuracy on well-formatted resumes
- **Scalability**: Tested with up to 1000 resumes in a single batch

## Limitations

- Requires well-formatted resumes for optimal parsing
- May struggle with highly creative or non-standard resume formats
- Skill extraction depends on text quality and clarity
- Currently supports English language only

## Future Enhancements

- [ ] Multi-language support
- [ ] Deep learning-based semantic matching
- [ ] Integration with ATS systems
- [ ] Real-time resume parsing API
- [ ] Support for video resumes analysis
- [ ] Bias detection and mitigation
- [ ] Candidate diversity insights

## Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for code style guidelines.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- spaCy team for the excellent NLP library
- Open-source resume parsing community
- Contributors and testers

## Support

- **Documentation**: [Full documentation](https://docs.example.com)
- **Issues**: [GitHub Issues](https://github.com/yourusername/resume-matching-system/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/resume-matching-system/discussions)
- **Email**: support@example.com

## Citation

If you use this system in your research or project, please cite:

```bibtex
@software{resume_matcher_2024,
  author = {Your Name},
  title = {Resume Matching System},
  year = {2024},
  url = {https://github.com/yourusername/resume-matching-system}
}
```

---

**Version**: 1.0.0  
**Last Updated**: March 2026  
**Maintained by**: gauravshinde-dev
