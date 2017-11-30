// First step : Add the languages.
// Second Step : add the string file.
// Third Step : configure string file for lacalization.
// Forth Step : add the keys to get the value.

// Now we ready to gets the value as language selection.

// Dear friends one point is missing. Take care name of string file is most important part of localization: Name must be as it is "Localizable"



import UIKit

class ViewController: UIViewController {

    @IBOutlet var lblCountryName: UILabel!
    
    override func viewDidLoad()
    {
        super.viewDidLoad()
        
      
        
    }

    @IBAction func english(_ sender: UIButton)
    {
        let path = Bundle.main.path(forResource: "en", ofType: "lproj")
        let bundal = Bundle.init(path: path!)! as Bundle
        
        lblCountryName.text = bundal.localizedString(forKey: "CounrtyName", value: nil, table: nil)
        
    }
    
    @IBAction func arabia(_ sender: UIButton) {
        
        let path = Bundle.main.path(forResource: "ar-SA", ofType: "lproj")
        let bundal = Bundle.init(path: path!)! as Bundle
        
        lblCountryName.text = bundal.localizedString(forKey: "CounrtyName", value: nil, table: nil)
        
    }
    // Now run the application.
    
    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
     
  
    }


}