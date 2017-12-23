// just put textView in place of textField for textViewLabel

import UIKit

class ViewController: UIViewController, UITextFieldDelegate {

    @IBOutlet var textField: UITextField!
   
    var kbHeight: CGFloat!
    
    override func viewDidLoad() {

        super.viewDidLoad()
        textField.delegate = self
    }
   
    func animateTextField(_ up: Bool) {

        let movement = (up ? -kbHeight : kbHeight)

        UIView.animate(withDuration: 0.3, animations: {

            self.view.frame = self.view.frame.offsetBy(dx: 0, dy: movement!)
        })
    }
  
    override func viewWillAppear(_ animated:Bool) {

        super.viewWillAppear(animated)
    
        NotificationCenter.default.addObserver(self, selector: #selector(ViewController.keyboardWillShow(_:)), name: NSNotification.Name.UIKeyboardWillShow, object: nil)
        NotificationCenter.default.addObserver(self, selector: #selector(ViewController.keyboardWillHide(_:)), name: NSNotification.Name.UIKeyboardWillHide, object: nil)
    }
  
    override func viewWillDisappear(_ animated: Bool) {

        super.viewWillDisappear(animated)
    
        NotificationCenter.default.removeObserver(self)
  }
  
    func keyboardWillShow(_ notification: Notification) {

        if let userInfo = notification.userInfo {

            if let keyboardSize = (userInfo[UIKeyboardFrameBeginUserInfoKey] as? NSValue)?.cgRectValue {
                kbHeight = keyboardSize.height
                self.animateTextField(true)
            }
    
        }
  
    }
    
    func keyboardWillHide(_ notification: Notification) {

        self.animateTextField(false)
    }
    
    func textFieldShouldReturn(_ textField: UITextField) -> Bool {

        textField.resignFirstResponder()
        
        return true
    }
    
  override func didReceiveMemoryWarning() {

    super.didReceiveMemoryWarning()
    // Dispose of any resources that can be recreated.
  }


}

