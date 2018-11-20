class LAMCourseService: LAMService {

    // request all courses
    static func requestCourses(withCompletionHandler success : LAMSuccess?, failure : LAMFailure?){
        let request = self.urlRequest(withUrl: self.getCourseUrl(), method: HTTPMethod.get)
        
        self.resume(withURLRequest: request, parserBuilder: { (_) -> LAMParser in
            return LAMCourseParser()
        }, success: success, failure: failure)
    }
    
    // Download image for specific course
    static func requestCourseLogo(for course: Course, success: LAMSuccess?, failure: LAMFailure?) {
        guard let imageUrl = course.logo else {
            failure?(nil, nil)
            return
        }
        
        self.resume(withImageUrl: imageUrl, success: success, failure: failure)
    }
    
    // Download current course image
    static func requestCurrentCourseLogo(success : LAMSuccess?, failure : LAMFailure?){
        guard let currentCourse = LAMCourseManager.shared.currentCourse, let imageUrl = currentCourse.logo else{
            failure?(nil,nil)
            return
        }
        
        self.resume(withImageUrl: imageUrl, success: success, failure: failure)
    }
}
