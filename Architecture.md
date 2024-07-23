# ShellSweepX Architecture

ShellSweepX is a web application designed for detecting and analyzing potential webshells. This document outlines the high-level architecture of the system.

## System Components

1. **Web Application (FastAPI)**: The core of ShellSweepX, handling HTTP requests and WebSocket connections.
2. **Database (SQLite)**: Stores findings, agent information, and other relevant data.
3. **Machine Learning Model**: Used for initial classification of files as potential webshells.
4. **YARA Rules Engine**: Performs pattern matching on files using custom YARA rules.
5. **AI Integration**: Utilizes GPT or Claude for in-depth analysis of potential webshells.
6. **Agent System**: Allows remote scanning and reporting from distributed agents.

## Architecture Diagram

[![](https://mermaid.ink/img/pako:eNplkt2O2jAQhV_F8lUrZVkSsgqJqkrhbzctqCwgVa3DhUkGsBrGUeJIyxLevZNQola9s2bOnPmO7QtPdAo84IdC5ke2mcQYinGmAM2WPTx8rl82m-Xjd9itdfILTM1GYiZLEy4jRkUW5vk2xhH71EhfKyjOjxGWUJBwLD6sX-fKAJtII3eyhI-ttFGGKLPzO9RsIhZztiCCrOutE4k1m4of4SpkUzwohP_nZiKMWIQGCNsojaR4Fis4aVoXHjr4FeS6YRndDUaFlmlCAWr2IrpU7Ba4JJey2t1u4g4d4_iGZXQBZc0iMVOYKjw06n9bX0S7mrj2mpqA6V9-YRTjrJU_Lzc1-yq-5YAUgm5ye--MM1mllG4uQjTHQucq-dMnL27xExQnqVJ6rUuMjMXcHOEEMQ_ouG8YTMxjvJJSVkavz5jwwBQVWLzKU2lgoiTBnHiwl1nZVaepogBdMZfIgwt_44Ftuz3PtR3X92zXt_2-b_EzDxyv1_eHjjNwnwauN3S9p6vF37Um337Pd3zPtx3b6Q-bgYHFobVf3H5Z-9naHT_bgYbu-hsupNPu?type=png)](https://mermaid.live/edit#pako:eNplkt2O2jAQhV_F8lUrZVkSsgqJqkrhbzctqCwgVa3DhUkGsBrGUeJIyxLevZNQola9s2bOnPmO7QtPdAo84IdC5ke2mcQYinGmAM2WPTx8rl82m-Xjd9itdfILTM1GYiZLEy4jRkUW5vk2xhH71EhfKyjOjxGWUJBwLD6sX-fKAJtII3eyhI-ttFGGKLPzO9RsIhZztiCCrOutE4k1m4of4SpkUzwohP_nZiKMWIQGCNsojaR4Fis4aVoXHjr4FeS6YRndDUaFlmlCAWr2IrpU7Ba4JJey2t1u4g4d4_iGZXQBZc0iMVOYKjw06n9bX0S7mrj2mpqA6V9-YRTjrJU_Lzc1-yq-5YAUgm5ye--MM1mllG4uQjTHQucq-dMnL27xExQnqVJ6rUuMjMXcHOEEMQ_ouG8YTMxjvJJSVkavz5jwwBQVWLzKU2lgoiTBnHiwl1nZVaepogBdMZfIgwt_44Ftuz3PtR3X92zXt_2-b_EzDxyv1_eHjjNwnwauN3S9p6vF37Um337Pd3zPtx3b6Q-bgYHFobVf3H5Z-9naHT_bgYbu-hsupNPu)


## Key Database Interactions

1. **Findings Table**:
   - Stores information about analyzed files
   - Fields: id, sha256, file_name, result, file_size, content, feedback, analysis, entropy, std_dev, vt_score, yara_matches, created_at, submitted_timestamp, last_analyzed_timestamp, submitting_agents

2. **Agents Table**:
   - Tracks information about remote agents
   - Fields: id, agent_id, computer_name, last_checkin

## Main Functionalities

1. **File Upload and Analysis**:
   - Files are uploaded and analyzed using the ML model
   - Results are stored in the findings table
   - YARA rules are applied if enabled

2. **Agent Reporting**:
   - Remote agents scan files and report results
   - Findings are stored in the database
   - Agent check-ins are recorded

3. **AI-Powered Triage**:
   - Suspicious files can be further analyzed using GPT or Claude
   - AI analysis results are stored in the findings table

4. **YARA Rule Management**:
   - Custom YARA rules can be added, updated, or deleted
   - Rules are stored as files in the YARA_RULES_DIR

5. **Dashboard and Reporting**:
   - Provides an overview of recent detections and statistics
   - Generates charts for trend analysis and webshell type distribution

6. **Real-time Updates**:
   - Uses WebSockets to broadcast updates to connected clients

7. **Settings Management**:
   - Allows configuration of API keys, YARA settings, and AI prompts
   - Settings are encrypted and stored in a file

## Data Flow

1. Files are uploaded or reported by agents
2. The ML model performs initial classification
3. YARA rules are applied if enabled
4. Results are stored in the database
5. Suspicious files can be triaged with AI for deeper analysis
6. Dashboard and reports are generated from the stored data
7. Real-time updates are broadcast to connected clients

This architecture allows ShellSweepX to efficiently process and analyze files, store results, and provide real-time updates to users, while also supporting distributed scanning through the agent system.