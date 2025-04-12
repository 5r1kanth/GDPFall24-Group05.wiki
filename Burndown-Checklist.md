## Completed(Completely tested and working)
| Requirement | Test Case Description                                                                 | Test Type     | Test Source |
|-------------|----------------------------------------------------------------------------------------|---------------|-------------|
| FR 2.2      | The system SHOULD provide tools for instructors to organize course content effectively, such as modules or units | Unit Testing  |  [TC 4.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%204.1.xlsx)           |
| FR 5.1      | The system SHALL provide quizzes for course assessment                                 | Unit Testing  |      [TC 6.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%206.1.xlsx)       |
| FR 5.3      | The system MAY allow learners to retry quizzes after receiving feedback                | Unit Testing  |      [TC 7.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%207.1.xlsx)       |
| FR 6.2      | The system SHOULD provide an interface for instructors to enter grades and comments for each quiz or assignment | Unit Testing  |    [TC 12.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%2012.1.xlsx)         |
| FR 10.2     | The system SHOULD allow learners to view their quiz results and progress in real-time  | Unit Testing  |      [TC 4.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%204.1.xlsx)       |
| FR 11.1     | The system SHALL manage permissions to ensure only authorized users can access specific features | Unit Testing  |      [TC 1.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%201.1.xlsx)       |
| FR 11.2     | The system SHALL NOT allow students to change course content or access features meant for instructors | Unit Testing  |     [TC 2.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%202.1.xlsx)        |

## Completed(Has tests but needs more tests or fixes)
| Requirement | Test Case Description                                                                                              | Test Type     | Test Source |
|-------------|---------------------------------------------------------------------------------------------------------------------|---------------|-------------|
| FR 1.1      | The system SHALL allow instructors to create new courses, including uploading video lectures and downloadable materials. | Unit Testing  |     [TC 10.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%2010.1.xlsx)        |
| FR 1.3      | The system MAY enable instructors to create quizzes and assignments as part of the course content                  | Unit Testing  |             [TC 6.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%206.1.xlsx)|
| FR 2.1      | The system SHALL allow instructors to manage existing courses, including updating content and materials            | Unit Testing  |             [TC 9.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%209.1.xlsx)|
| FR 4.1      | The system SHALL allow instructors to upload and provide downloadable materials for each course                    | Unit Testing  |             [TC 8.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%208.1.xlsx)|
| FR 6.1      | The system SHALL allow instructors to manually grade quizzes and assignments                                        | Unit Testing  |             [TC 7.1](https://github.com/5r1kanth/GDPFall24-Group05/blob/main/Test%20Cases/TC%207.1.xlsx)|


## Completed(Untestable)
| Requirement | Test Case Description                                                                                          | Reason                                      |
|-------------|---------------------------------------------------------------------------------------------------------------|---------------------------------------------|
| FR 1.2      | The system SHOULD provide an intuitive interface for instructors to set course titles, descriptions, and objectives | its comes under UI testing                  |
| FR 3.1      | The system SHALL support video streaming for all course lectures                                               | its comes under UI testing                  |
| FR 3.2      | The system SHOULD allow users to control video playback speed and enable subtitles                             | its comes under UI testing                  |
| FR 3.3      | The system SHALL integrate with a CDN for efficient video streaming                                            | its comes under UI testing                  |
| FR 4.3      | The system MAY enable users to download course materials for offline access                                    | its comes under UI testing                  |
| FR 7.1      | The system SHALL automatically generate certificates upon course completion                                    | its comes under UI testing (certificate generated in frontend) |
| FR 8.1      | The system SHOULD provide a comprehensive course catalog with filtering options for categories, difficulty, and other attributes | its comes under UI testing                  |
| FR 8.2      | The system SHOULD include a robust search feature allowing users to find courses based on keywords, topics, or instructors | its comes under UI testing                  |
| FR 10.1     | The system SHALL track learner progress through courses, displaying detailed reports on strengths and areas for improvement | its comes under UI testing                  |

## Completed(Untested)
| Requirement | Test Case Description                                                                                                                             | Reason                          |
|-------------|----------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------|
| FR 4.2      | The system SHOULD support various file formats for downloadable content, such as PDFs, documents, and presentations | Comes under Manual Testing  |
| FR 6.2      | The system SHOULD allow customization of certificates to match institutional branding                                                            | its comes under UI testing     |
| FR 9.1      | The system SHOULD provide a robust search feature that allows learners to find courses using various criteria, such as keywords, difficulty levels, topics, or instructor names | its comes under UI testing     |
| FR 9.2      | The system SHOULD enable users to search across multiple course attributes (e.g., content type, course duration) to ensure they can easily locate the most relevant courses | its comes under UI testing     |
| FR 7.3      | The system SHALL NOT issue certificates unless all course requirements are completed and verified                  |   |

## Uncompleted
| Requirement | Test Case Description                                                                                         |
|-------------|--------------------------------------------------------------------------------------------------------------|
| FR 5.2      | The system SHOULD adjust quiz difficulty based on learner performance                                         |
| FR 6.3      | The system MAY offer analytics on quiz performance for instructors to assist in grading                      |
