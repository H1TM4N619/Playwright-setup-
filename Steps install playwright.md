name: Playwright Setup Documentation

description: >
  This documentation explains how to install and run Playwright with Python on a Linux system.

prerequisites:
  - Python >= 3.8
  - pip (Python package manager)
  - Git installed

check_versions:
  - command: python3 --version
  - command: pip3 --version
  - command: git --version

installation_steps:
  - step: Clone repository
    command: |
      git clone https://github.com/your-username/your-repo.git
      cd your-repo

  - step: Create virtual environment
    command: |
      python3 -m venv venv
      source venv/bin/activate

  - step: Install Playwright
    command: pip install playwright

  - step: Install Browsers
    command: playwright install

verification:
  create_file: test_example.py
  code: |
    from playwright.sync_api import sync_playwright

    with sync_playwright() as p:
        browser = p.chromium.launch(headless=True)
        page = browser.new_page()
        page.goto("https://example.com")
        print("Page title:", page.title())
        browser.close()
  run: python test_example.py
  expected_output: "Page title: Example Domain"

project_structure:
  - venv/               # Virtual environment
  - test_example.py     # Sample Playwright script
  - requirements.txt    # Dependencies (optional)
  - README.md           # Documentation

optional:
  - step: Save dependencies
    command: pip freeze > requirements.txt

next_steps:
  - Install pytest-playwright
  - Run tests with pytest
  - Integrate with CI/CD pipelines
