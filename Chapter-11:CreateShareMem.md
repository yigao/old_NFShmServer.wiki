# 创建共享内存:NFCSharedMem*	NFCSharedMemModule::CreateShareMem(int iKey, size_t siSize, EN_OBJ_MODE enInitFlag, bool bCheckShmInitSuccessFlag)
## 在windows上创建:
   	std::string shmFileName = NF_FORMAT("{}_shm_key_{}.bus", m_pPluginManager->GetAppName(), iKey);
	//std::wstring wShmFileName = NFStringUtility::s2ws(shmFileName);
	hShmID = OpenFileMapping(FILE_MAP_ALL_ACCESS, false, shmFileName.c_str());

	if (hShmID == nullptr)
	{
		HANDLE hFileID = CreateFile(shmFileName.c_str(), GENERIC_READ | GENERIC_WRITE, FILE_SHARE_READ | FILE_SHARE_WRITE, NULL, OPEN_ALWAYS, FILE_FLAG_SEQUENTIAL_SCAN, NULL);

		if (hFileID == nullptr)
		{
			NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem CreateFile error:{}, {}", errno, strerror(errno));
			NFSLEEP(1);
			exit(-1);
		}

		hShmID = CreateFileMapping(hFileID, nullptr, PAGE_READWRITE, 0, static_cast<DWORD>(siTempShmSize), shmFileName.c_str());

		if (hShmID == nullptr)
		{
			NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem CreateFile error:{}, {}", errno, strerror(errno));
			NFSLEEP(1);
			exit(-1);
		}

		NFLogInfo(NF_LOG_SYSTEMLOG, 0, "shm ori mode {} change to mode {}(mode 1:Init, 2:Recover)", enInitFlag, EN_OBJ_MODE_INIT);

		enInitFlag = EN_OBJ_MODE_INIT;
	}

	pAddr = (void*)MapViewOfFile(hShmID, FILE_MAP_ALL_ACCESS, 0, 0, siTempShmSize);
	if (pAddr == nullptr)
	{
		CloseHandle(hShmID);
		NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem MapViewOfFile error:{}, {}", errno, strerror(errno));
		NFSLEEP(1);
		exit(-1);
	}
	else
	{
		NFCSharedMem::pbCurrentShm = (char*)pAddr;
		NFCSharedMem::s_bCheckInitSuccessFlag = enInitFlag;
		pShm = new NFCSharedMem(iKey, siTempShmSize, enInitFlag, hShmID);
	}
## 在linux上创建:
   	if ((hShmID = shmget(iKey, siTempShmSize, IPC_CREAT | IPC_EXCL | 0666)) < 0)
	{
        NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem failed for error:{}, {}", errno, strerror(errno));
        //no space left
        if (errno == 28) {
            NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem failed for error:{}, {}", errno, strerror(errno));
            NFSLEEP(1000);
            exit(-1);
        }

		//有可能是已经存在同样的key_shm,则试图连接
		NFLogDebug(NF_LOG_SYSTEMLOG, 0, "same shm  exist, now try to attach it ... ");
		if ((hShmID = shmget(iKey, siTempShmSize, 0666)) < 0)
		{
            NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem failed for error:{}, {}", errno, strerror(errno));
			if ((hShmID = shmget(iKey, 0, 0666)) < 0)
			{
				NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem failed for error:{}, {}", errno, strerror(errno));
				NFSLEEP(1000);
				exit(-1);
			}
			else
			{
				NFLogDebug(NF_LOG_SYSTEMLOG, 0, "rm the exsit shm ...");
				if (EN_OBJ_MODE_INIT == enInitFlag)
				{
					if (shmctl(hShmID, IPC_RMID, NULL))
					{
						NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem rm failed for {}, {}", errno, strerror(errno));
						NFSLEEP(1000);
						exit(-1);
					}

					if ((hShmID = shmget(iKey, siTempShmSize, IPC_CREAT | IPC_EXCL | 0666)) < 0)
					{
						NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem alloc failed for  {}, {}", errno, strerror(errno));
						NFSLEEP(1000);
						exit(-1);
					}
				}
				else
				{
					NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem shm already exist, but size not match, alloc failed for  {}, {}", errno, strerror(errno));
					NFSLEEP(1000);
					exit(-1);
				}
			}
		}
		else
		{
			NFLogDebug(NF_LOG_SYSTEMLOG, 0, "attach succ ");
		}
	}
	else
	{
		NFLogInfo(NF_LOG_SYSTEMLOG, 0, "shm ori mode {} change to mode {}(mode 1:Init, 2:Recover)", enInitFlag, EN_OBJ_MODE_INIT);
		enInitFlag = EN_OBJ_MODE_INIT;
	}

	struct shmid_ds stDs;

	int iRetCode = shmctl(hShmID, IPC_STAT, &stDs);
	if (iRetCode != 0)
	{
		NFLogError(NF_LOG_SYSTEMLOG, 0, "CSharedMem shmctl Failed");
		return NULL;
	}

	if (siTempShmSize != stDs.shm_segsz)
	{
		NFLogError(NF_LOG_SYSTEMLOG, 0, "CSharedMem Invalid ReqShmSize With Shm, ReqShmSize:{}  ActShmSize:{} ShmID:{} ShmKey:{}", siTempShmSize, stDs.shm_segsz, hShmID, iKey);
		return NULL;
	}

	NFLogInfo(NF_LOG_SYSTEMLOG, 0, "CSharedMem ReqShmSize:{} ActShmSize:{} ShmID:{} ShmKey:{}", siTempShmSize, stDs.shm_segsz, hShmID, iKey);
	//try to access shm
	if ((pAddr = shmat(hShmID, NULL, 0)) == (char *)-1)
	{
		NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem shmat failed for  {}, {}", errno, strerror(errno));
		NFSLEEP(1000);
		exit(-1);
	}

	NFLogInfo(NF_LOG_SYSTEMLOG, 0, "shmat return {}", (void*)pAddr);

	if (pAddr != (void *)-1)
	{
		NFCSharedMem::pbCurrentShm = (char*)pAddr;
		NFCSharedMem::s_bCheckInitSuccessFlag = enInitFlag;
		pShm = new NFCSharedMem(iKey, siTempShmSize, enInitFlag, hShmID);
	}
	else
	{
		NFLogError(NF_LOG_SYSTEMLOG, 0, "shmat failed for  {}, {}", errno, strerror(errno));
		NFSLEEP(1000);
		exit(-1);
	}
		hShmID = CreateFileMapping(hFileID, nullptr, PAGE_READWRITE, 0, static_cast<DWORD>(siTempShmSize), shmFileName.c_str());

		if (hShmID == nullptr)
		{
			NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem CreateFile error:{}, {}", errno, strerror(errno));
			NFSLEEP(1);
			exit(-1);
		}

		NFLogInfo(NF_LOG_SYSTEMLOG, 0, "shm ori mode {} change to mode {}(mode 1:Init, 2:Recover)", enInitFlag, EN_OBJ_MODE_INIT);

		enInitFlag = EN_OBJ_MODE_INIT;
	}

	pAddr = (void*)MapViewOfFile(hShmID, FILE_MAP_ALL_ACCESS, 0, 0, siTempShmSize);
	if (pAddr == nullptr)
	{
		CloseHandle(hShmID);
		NFLogError(NF_LOG_SYSTEMLOG, 0, "CreateShareMem MapViewOfFile error:{}, {}", errno, strerror(errno));
		NFSLEEP(1);
		exit(-1);
	}
	else
	{
		NFCSharedMem::pbCurrentShm = (char*)pAddr;
		NFCSharedMem::s_bCheckInitSuccessFlag = enInitFlag;
		pShm = new NFCSharedMem(iKey, siTempShmSize, enInitFlag, hShmID);
	}