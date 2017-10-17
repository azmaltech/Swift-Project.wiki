
func shareBtnClick(_ sender: Any) {
    print("share this item")
    
    let alert = UIAlertController(title: "Share", message: "Share azmal tech application", preferredStyle: .actionSheet)
    
    //first Action
    let actionOne = UIAlertAction(title: "Share on FaceBook", style: .default) { (action) in
        
        //checking if user is connect to facebook
        if SLComposeViewController.isAvailable(forServiceType: SLServiceTypeFacebook) {
            
            let post = SLComposeViewController(forServiceType: SLServiceTypeFacebook)!
            
            post.setInitialText("A poem of day")
            post.add(UIImage(named: "default"))
            
            self.window?.rootViewController?.present(post, animated: true, completion: nil)
            
        } else {
            self.showAlert(service: "Facebook")
        }
    }
    
    //second action
    let actionTwo = UIAlertAction(title: "Share on Twitter", style: .default) { (action) in
        
        if SLComposeViewController.isAvailable(forServiceType: SLServiceTypeTwitter){
            
            let post2 = SLComposeViewController(forServiceType: SLServiceTypeTwitter)!
            post2.setInitialText("a poem of the day")
            post2.add(UIImage(named: "defaultImage2"))
            
            self.window?.rootViewController?.present(post2, animated: true, completion: nil)
        } else {
            self.showAlert(service: "Twitter")
        }
    }
    
    
    //thired action
    let actionThree = UIAlertAction(title: "Share on SinaWeibo", style: .default) { (action) in
        
        if SLComposeViewController.isAvailable(forServiceType: SLServiceTypeSinaWeibo){
            
            let post3 = SLComposeViewController(forServiceType: SLServiceTypeSinaWeibo)!
            post3.setInitialText("a poem of the day")
            post3.add(UIImage(named: "defaultImage2"))
            
            self.window?.rootViewController?.present(post3, animated: true, completion: nil)
        } else {
            self.showAlert(service: "Sina Weibo")
        }
    }
    
    let cancelAction = UIAlertAction(title: "Cancel", style: .cancel, handler: nil)
    
    alert.addAction(actionOne)
    alert.addAction(actionTwo)
    alert.addAction(actionThree)
    alert.addAction(cancelAction)
    
    
    self.window?.rootViewController?.present(alert, animated: true, completion: nil)
    
}

