# 🆘 Troubleshooting Guide - AI Gmail Manager V3

**Having issues? Don't worry! This guide will help you solve common problems step by step.**

## 🚨 Emergency Quick Fixes

### App Won't Start At All
1. **Try the installer**: Double-click `INSTALL_AND_RUN.bat`
2. **Check Python**: Open Command Prompt, type `python --version`
3. **Run as Admin**: Right-click the .bat file → "Run as administrator"
4. **Manual launch**: Navigate to folder, type `python gui/Ai_Gmail_ManagerV3_GUI.py`

### App Crashes Immediately
1. **Check error messages** in the command window
2. **Missing files**: Re-download the complete ZIP file
3. **Antivirus**: Temporarily disable antivirus and try again
4. **Dependencies**: Run `pip install -r requirements.txt`

---

## 📧 Gmail Connection Issues

### ❌ "Gmail connection failed"

#### Symptom: Can't connect to Gmail, authentication errors

#### Solutions:

**1. Check Your Credentials**
- ✅ Use your full Gmail address (not just username)
- ✅ Use App Password (16 characters with spaces)
- ❌ Don't use your regular Gmail password
- ❌ Don't use quotes around the password

**2. Verify App Password Setup**
- Go to [Google Account Security](https://myaccount.google.com/security)
- Ensure "2-Step Verification" is ON
- Generate a new App Password if needed
- Copy/paste the password (don't type it)

**3. Check Internet Connection**
- Test other websites work
- Disable VPN temporarily
- Try different network if available

**4. Gmail Settings**
- Ensure IMAP is enabled in Gmail settings
- Check if your account has any restrictions
- Try logging into Gmail web interface first

### ❌ "IMAP command error" or "Could not parse command"

#### Symptom: Connection works but operations fail

#### Solutions:

**1. Reduce Email Count**
- Start with 50 emails instead of "All Available"
- Gmail has rate limits for external apps
- Process in smaller batches

**2. Wait and Retry**
- Gmail may be temporarily busy
- Wait 5-10 minutes between attempts
- Restart the application

**3. Check Gmail Status**
- Visit [Gmail Status Page](https://status.google.com)
- Ensure Gmail services are operational

---

## 🤖 AI Classification Problems

### ❌ "AI classifier not available"

#### Symptom: AI features don't work, only basic classification

#### Solutions:

**1. Check File Installation**
- Ensure `smart_learning_classifier.py` exists
- Verify all files downloaded correctly
- Re-download if any files missing

**2. Python Dependencies**
- Run: `pip install scikit-learn pandas numpy nltk`
- Restart the application
- Check for error messages during startup

**3. Database Issues**
- Delete `smart_learning.db` file
- Restart app to create fresh database
- Try "AI Learn from Starred" again

### ❌ "No starred emails found" or "Learned from 0 emails"

#### Symptom: AI learning doesn't find your starred emails

#### Solutions:

**1. Check Gmail Stars**
- Open Gmail web interface
- Ensure you have starred emails (⭐ button)
- Stars must be visible in Gmail

**2. Folder Permissions**
- AI looks in "Starred" folder and inbox
- Ensure IMAP access to all folders
- Try starring a few recent emails

**3. Email Count Settings**
- Increase email count to find more starred emails
- Use "All Available" if you have many starred emails

---

## 🖥️ Application Interface Issues

### ❌ GUI Window Problems

#### Symptom: Window too small, elements cut off, scrolling not working

#### Solutions:

**1. Window Sizing**
- Drag window corners to resize
- Maximize window if needed
- Check display scaling settings (Windows)

**2. Scrolling Issues**
- Use mouse wheel in main area
- Try clicking and dragging scrollbar
- Restart app if scrolling stuck

**3. Display Problems**
- Right-click desktop → Display Settings
- Set scaling to 100% if possible
- Try different screen resolution

### ❌ "Boxes disappear" or Elements Missing

#### Symptom: Parts of interface vanish or overlap

#### Solutions:

**1. Refresh Interface**
- Restart the application
- Try resizing the window
- Switch between tabs

**2. Theme Issues**
- Windows theme conflicts
- Try Windows basic theme
- Update display drivers

### ❌ Charts Not Showing

#### Symptom: Analytics charts are blank or missing

#### Solutions:

**1. Data Requirements**
- Need to run classification first
- Charts require email data to display
- Try "Preview Emails" then check charts

**2. Graphics Libraries**
- Run: `pip install matplotlib seaborn`
- Restart application
- Check for graphics driver updates

---

## ⚙️ Processing and Performance Issues

### ❌ "Processing stuck" or Very Slow

#### Symptom: Operations take forever or seem frozen

#### Solutions:

**1. Patience for Large Inboxes**
- 1000+ emails can take 10-30 minutes
- Check progress messages in output
- Don't close app during processing

**2. Reduce Load**
- Lower email count (50-100)
- Close other applications
- Ensure stable internet connection

**3. Kill and Restart**
- Click "🔴 KILL OPERATION" button
- Wait 30 seconds
- Restart application if needed

### ❌ "Emails not moving" in Live Mode

#### Symptom: Classification runs but emails stay in inbox

#### Solutions:

**1. Check Mode Settings**
- Ensure "🔴 LIVE MODE" is active (red text)
- Verify "Process Emails (Real Actions)" is checked
- Look for confirmation dialog

**2. Gmail Permissions**
- App Password must have full access
- Check Gmail IMAP settings
- Try with smaller batch first

**3. Review Classification Results**
- Many emails might be classified as "Important"
- AI keeps important emails in inbox
- Check output logs for actual actions

---

## 🐛 Error Messages and Codes

### Python Errors

#### `ModuleNotFoundError: No module named 'X'`
**Solution**: Run `pip install -r requirements.txt`

#### `Permission denied` or `Access is denied`
**Solution**: Run as Administrator, check antivirus

#### `UnicodeDecodeError`
**Solution**: Some emails have special characters, this is normal and handled

#### `ConnectionResetError`
**Solution**: Network issue, check internet connection

### Gmail API Errors

#### `BAD [b'Could not parse command']`
**Solution**: Reduce email count, wait and retry

#### `NO [b'Invalid credentials']`
**Solution**: Check App Password, ensure 2FA enabled

#### `BYE [b'Too many simultaneous connections']`
**Solution**: Close other email clients, wait 5 minutes

---

## 🔧 Advanced Troubleshooting

### Debug Mode

**Enable detailed logging**:
1. Open Command Prompt in the app folder
2. Run: `python gui/Ai_Gmail_ManagerV3_GUI.py --debug`
3. Check detailed output for specific errors

### Clean Installation

**Start fresh if nothing works**:
1. Delete entire `Email_Scraper` folder
2. Re-download ZIP from GitHub
3. Extract to new location
4. Run `INSTALL_AND_RUN.bat`

### Check System Requirements

**Minimum requirements**:
- Windows 10 or newer
- Python 3.11 or newer
- 4GB RAM minimum
- Stable internet connection
- Gmail account with 2FA

### File Permissions

**If files won't run**:
1. Right-click folder → Properties → Security
2. Ensure your user has "Full Control"
3. Try different folder location (like Documents)
4. Disable "Controlled Folder Access" in Windows Defender

---

## 📞 Getting Help

### Before Asking for Help

**Collect this information**:
1. **Operating System**: Windows version
2. **Python Version**: Run `python --version`
3. **Error Messages**: Copy exact text from console
4. **What you were doing**: Step-by-step what happened
5. **Screenshots**: If GUI issues, take screenshots

### Where to Get Help

1. **Check this guide first** - Most issues covered here
2. **Review README.md** - Detailed setup instructions
3. **GitHub Issues** - Create new issue with details above
4. **Community Forums** - Check discussions tab on GitHub

### Creating a Good Bug Report

**Include**:
- Clear description of problem
- Steps to reproduce
- Expected vs actual behavior
- Error messages (copy/paste, don't screenshot text)
- Your system information
- What you've already tried

**Example**:
```
Problem: GUI crashes when clicking "AI Classify Emails"
Steps: 1. Launch app, 2. Enter credentials, 3. Click classify button
Error: "AttributeError: 'NoneType' object has no attribute 'get'"
System: Windows 11, Python 3.11.5
Tried: Restarting app, reducing email count to 50
```

---

## ✅ Prevention Tips

### Avoid Common Problems

1. **Always start with Demo Mode** - Test safely first
2. **Use small email counts initially** - Build up gradually
3. **Keep credentials secure** - Don't share App Password
4. **Regular backups** - Export important emails first
5. **Update regularly** - Check for new versions
6. **Monitor Gmail quota** - Don't exceed API limits

### Best Practices

1. **Stable environment**: Close unnecessary programs during processing
2. **Good internet**: Avoid WiFi issues during long operations
3. **Patience**: Large inboxes take time to process
4. **Incremental**: Process emails in batches, not all at once
5. **Backup**: Export important emails before major changes

---

**Still having issues? Don't give up! Every problem has a solution. 💪**

**Remember**: When in doubt, try Demo Mode first - it's always safe! 🛡️
