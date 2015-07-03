Imagine we want to save some PNG Images as Java classes:

	JFrame frame = new JFrame();
	JFileChooser fd = new JFileChooser();
	fd.setCurrentDirectory(new File("C:\\home\\java\\src\\projects\\myproject\\processed\\"));
	fd.setFileSelectionMode(JFileChooser.FILES_AND_DIRECTORIES);

	String defType = "png";
	String prefix = "";

	if (fd.showOpenDialog(frame) == JFileChooser.APPROVE_OPTION) {
	    final File selectedFile = fd.getSelectedFile();
	    String outputRootDir = "C:\\home\\java\\src\\projects\\myproject\\src\\";
	    
	    String destPackage = "com.myproject.icons";
	    String[] imports = new String[] { "com.smartg.res.Resource", "com.smartg.res.AbstractResource" };
	    String[] interfaces = new String[] { "Resource" };
	    String _extends = "AbstractResource";
	    ResourceCreator rc = new ResourceCreator(outputRootDir, destPackage, imports, interfaces, _extends);

	    rc.defaultType = defType;
	    rc.prefix = prefix;
	    rc.processFile(selectedFile, true);
	}
	System.exit(0);